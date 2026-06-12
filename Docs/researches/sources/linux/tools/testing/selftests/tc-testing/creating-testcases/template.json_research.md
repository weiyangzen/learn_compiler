# Research: sources/linux/tools/testing/selftests/tc-testing/creating-testcases/template.json

## Purpose
`template.json` is a skeleton for authoring new tc-testing JSON files. It provides the required object structure with empty placeholders.

## Important APIs/Data Structures
The file is a JSON array with two placeholder test objects. Fields include `id`, `name`, `category`, `setup`, `cmdUnderTest`, `expExitCode`, `verifyCmd`, `matchPattern`, `matchCount`, and `teardown`.

## Control Flow
The template is not meant to execute as-is. Authors fill in fields so the tdc runner can execute setup, command, verification, match counting, and teardown phases.

## Dependencies
It depends on the schema described in `AddingTestCases.txt` and the tdc JSON loader. Once filled, commands may depend on tc, iproute2, plugins, or kernel features.

## Integration Points
This template is the starting point for new test catalogs under `tc-tests` or external directories loaded with tdc options.

## Risks
If run unchanged, empty ids and commands are invalid or meaningless. Authors must generate unique ids and provide precise regexes and cleanup commands.

## Test/Build Signals
The only useful signal for the raw template is JSON syntax validity. Filled-in copies should be validated by tdc discovery and execution.
