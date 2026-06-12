# Research: sources/llvm-project/lldb/test/API/functionalities/postmortem/elf-core/thread_crash/main.mk

## Purpose
This make fragment configures the multithreaded crash fixture build, including pthread or harness options needed for core generation. The file has 3 source lines and belongs to the focused `group_006165` LLDB functionality/postmortem subset.

## Important APIs/data structures
Make variables: CXX_SOURCES, ENABLE_THREADS. Includes: Makefile.rules. Explicit targets: none detected.

## Control Flow
The LLDB test harness invokes make, this fragment sets local variables or includes shared rules, and the included rules compile the adjacent fixture executable or support artifacts before the Python test loads them.

## Dependencies
This file depends on LLDB shared Makefile rules. It is intentionally coupled to the path-local LLDB API test layout and generated build artifacts.

## Integration Points
Integration point: the LLDB API test runner discovers the Python test, Makefile, script, or YAML fixture by directory convention and uses build artifacts from the same test directory. Referenced listed files: `sources/llvm-project/lldb/test/API/functionalities/postmortem/elf-core/thread_crash/main.cpp`, `sources/llvm-project/lldb/test/API/functionalities/pointer_num_children/Makefile`, `sources/llvm-project/lldb/test/API/functionalities/postmortem/elf-core/main.c`.

## Risks
Build variable changes can alter debug-info format, architecture flags, or artifact names expected by the test harness.

## test/build signals
Successful make invocation in the LLDB API test harness is the key build signal.
