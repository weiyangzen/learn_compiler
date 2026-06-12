# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.nonmembers/string.io/lit.local.cfg

## Purpose
This lit configuration file marks the local string I/O tests unsupported when the libc++ test configuration lacks localization. The affected tests use iostreams, and the test suite treats iostream functionality as dependent on localization support.

## Important APIs/Data Structures
The only data structure is lit's `config` object. The file checks whether the string `no-localization` is present in `config.available_features` and sets `config.unsupported = True` when it is. There are no C++ APIs in this file; it is test-runner metadata.

## Control Flow
When lit discovers tests in this directory, it loads this local configuration before executing them. If the feature probe says localization is absent, the assignment marks every test below the directory as unsupported. Otherwise no state is changed and the C++ test files run normally.

## Dependencies
The file depends on LLVM lit's Python configuration environment and the feature names produced by the libc++ test configuration. It has no project-code dependencies and no imports.

## Integration Points
This configuration is the directory-level gate for `basic_string` nonmember I/O tests such as `getline`, stream extraction, and stream insertion. It prevents false failures in libc++ configurations intentionally built without localization-enabled iostream support.

## Risks
If the feature name changes or localization support is misdetected, the I/O tests could be skipped when they should run or run when the environment cannot support them. Because the gate applies to the whole directory, an incorrect setting affects multiple reports in this work item.

## Test/Build Signals
The build/test signal is lit test selection rather than C++ compilation. With `no-localization` present, tests in this directory should report unsupported. Without it, they should compile and run according to their individual `.pass.cpp` assertions.
