# WriteImage Cucumber Utilities

The WriteImage Cucumber Utilities library provides several tools to simplify JUnit-based Cucumber testing of applications.

## Cucubmer Debugger

The Cucumber Debugger displays the Gherkin statements in the log as they are being executed. It displays the Gherkin and Java file name and line number references as well.

Add (or merge) the following annotation to your Junit class to register the Cucumber Debugger.

```
@ConfigurationParameter(
    key = Constants.PLUGIN_PROPERTY_NAME,
    value = "com.writeimage.testing.cucumber.CucumberDebugger")
```

## Cucumber Scenario Context

The Cucumber Scenario Context creates a thread local map holding values for the duration of each Gherkin scenario.         

Add (or merge) the following annotation to your Junit class to register the Cucumber Scenario Context.

```
@ConfigurationParameter(
    key = Constants.GLUE_PROPERTY_NAME,
    value = "com.writeimage.testing.cucumber.glue")
```

The Cucumber Scenario Context also provides some utility methods to aid in testing.

### executeWhen

There are several available versions of 'executeWhen' that provide optional setup, execution and optional tear down methods. The 'executeWhen' methods will store the results of the execution in the Scenario Context for later retrieval.

### executePerformanceTest

There are two available versions of 'executePerformanceTest' that provide similar functionality as 'executeWhen' including setup and tear down. 

The performance test methods allow you to pass in the following parameters to control your performance test:
- executions - the total number of executions that you want to run
- threads - the number of threads you want to run
- timeout - the maximum amount of time in milliseconds that you want to allow for the test to run
- passTime (optional) - the amount of time in milliseconds that an execution must not exceed in order to pass
- passThreshold (optional) - the percentage of tests that must pass in order for the performance test to pass

Note that the performance test will run one un-timed test on each thread to warm the thread prior to executing the test.

### assertPerformanceTest

This method will assert that the previously executed performance test passed. This allows you to separate the execution and assertion of a performance test across two Gherkin steps.

This method takes two parameters that were excluded from the 'executePerformanceTest' method:
- passTime - the amount of time in milliseconds that an execution must not exceed in order to pass
- passThreshold - the percentage of tests that must pass in order for the performance test to pass

### setInputObject

This method sets the input object to be used later in the scenario. This object can be extracted from the scenario context during the scenario and modified or used during execution and later assertions.

### setResult

This method sets the test result ('executeWhen' uses this method) so it can later be inspected to ensure the test ran correctly.

### set

This method allows you to set any variable in the scenario context.

### getInputObject

This methods allows you to extract a previously set input object.

### getResult 

This method allows you to extract a previously set result object.

### getException

This method allows you to extract an exception that has been thrown. The execute methods will set this if they detect an exception.

### get

This method allow you to extract a previously set object.

### hasResult

This method will return a boolean indicating if an execute method returned a result.

### threwException

This method will return a boolean indicating if an exception was thrown.

