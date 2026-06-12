# Research: sources/llvm-project/libcxx/utils/libcxx/test/features/__init__.py

## Purpose
This module assembles the default libc++ lit feature list from individual feature families.

## Important APIs and Data Structures
`DEFAULT_FEATURES` is the exported ordered list. It concatenates feature lists from `compiler`, `libcxx_macros`, `platform`, `localization`, `gdb`, `misc`, and `availability`.

## Control Flow
At import time, the module imports all feature submodules and appends their `features` lists in a deliberate order. The comment notes that some features depend on earlier detected features.

## Dependencies
It depends on sibling modules `availability`, `compiler`, `gdb`, `libcxx_macros`, `localization`, `misc`, and `platform`.

## Integration Points
Lit configuration code can pass `DEFAULT_FEATURES` to `libcxx.test.config.configure()` to enable the standard libc++ feature detection pipeline.

## Risks
Changing ordering can break dependent predicates, especially availability features that evaluate previously added target or standard-library features. Import-time probe definitions should avoid doing expensive work before feature evaluation.

## Test/Build Signals
The signal is successful import and a lit run where compiler/platform/libc++ macro features appear before dependent availability features are evaluated.
