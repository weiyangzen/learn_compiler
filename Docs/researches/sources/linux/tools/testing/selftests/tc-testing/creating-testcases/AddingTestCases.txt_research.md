# Research: sources/linux/tools/testing/selftests/tc-testing/creating-testcases/AddingTestCases.txt

## Purpose
This document describes how to add JSON test cases to tc-testing. It explains discovery, required fields, command phases, expected exit codes, verification commands, regex matching, and cleanup.

## Important APIs/Data Structures
The documented JSON schema includes `id`, `name`, optional `skip`, optional `dependsOn`, `category`, `setup`, `cmdUnderTest`, `expExitCode`, `verifyCmd`, `matchPattern`, `matchCount`, and `teardown`. Setup and teardown entries may be plain command strings or lists containing a command plus acceptable exit codes.

## Control Flow
The tdc runner recursively searches `tc-tests` or user-specified paths, executes setup commands, runs `cmdUnderTest`, compares exit status with `expExitCode`, executes `verifyCmd`, checks regex match count, and then runs teardown commands to restore state.

## Dependencies
It depends on JSON syntax, Python regex semantics, the tdc runner, tc/iproute2 commands, and any plugins/categories referenced by the test case.

## Integration Points
This file is the authoring guide for the JSON examples and action catalogs in this directory. It explains why the action JSON files have repeated setup/verify/teardown blocks.

## Risks
Regex strings must satisfy both JSON escaping and Python regular expression parsing, which is easy to get wrong. Poorly specific `matchPattern` values can produce false positives. Cleanup omissions can contaminate later tests.

## Test/Build Signals
Valid JSON loads successfully in tdc. Functional success is a test case reporting the expected exit code and match count while leaving no residual qdiscs, filters, or actions.
