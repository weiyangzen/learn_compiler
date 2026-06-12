# Research: sources/linux/tools/testing/selftests/tc-testing/creating-testcases/example.json

## Purpose
`example.json` provides simple sample tc-testing test cases that exercise the framework without relying on complex tc features. It demonstrates setup, command execution, verification, and teardown shape.

## Important APIs/Data Structures
The file is a JSON array of three test objects with ids `1f`, `2f`, and `3f`, category `example`, and fields such as `setup`, `cmdUnderTest`, `expExitCode`, `verifyCmd`, `matchPattern`, `matchCount`, and `teardown`.

## Control Flow
The first case creates a directory, runs `touch`, verifies with `ls`, and removes the directory. The second case tests `ls` against a setup-created file without a meaningful verification step. The third runs a simple `ip` link command with empty setup and teardown.

## Dependencies
It depends on basic shell commands and iproute2 `ip`, plus the tdc JSON runner. It is not tied to kernel tc action features.

## Integration Points
The file acts as a concrete counterpart to `AddingTestCases.txt` and `template.json`, showing minimal valid cases for new authors.

## Risks
The sample uses generic filesystem paths such as `mytest`, so running in a dirty directory could collide with existing files. As documentation-like test data, it may not be part of regular production test suites.

## Test/Build Signals
JSON parse success confirms schema validity. Runtime success demonstrates tdc can process simple setup, command, match, and teardown phases.
