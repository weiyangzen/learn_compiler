# Research: sources/llvm-project/lldb/test/API/functionalities/postmortem/elf-core/gcore/make-core.sh

## Purpose
This shell helper runs the gcore fixture under LLDB or system tooling to produce an ELF core artifact for the API test. The file has 56 source lines and belongs to the focused `group_006165` LLDB functionality/postmortem subset.

## Important APIs/data structures
Shell variables: OS. External/control commands observed: gcore, rm, make, ulimit, echo.

## Control Flow
The script is run as a fixture-generation helper: it prepares the environment, launches or crashes the compiled test program as needed, captures a core artifact, and leaves that artifact for the API test to load. Error handling depends on shell exit status and host core-generation behavior.

## Dependencies
This file depends on core/minidump loading support, host shell and core-generation tools. It is intentionally coupled to the path-local LLDB API test layout and generated build artifacts.

## Integration Points
Integration point: the LLDB API test runner discovers the Python test, Makefile, script, or YAML fixture by directory convention and uses build artifacts from the same test directory. Referenced listed files: `sources/llvm-project/lldb/test/API/functionalities/postmortem/elf-core/thread_crash/main.mk`.

## Risks
Host core-pattern settings, permissions, and tool availability can make generated artifacts non-deterministic.

## test/build signals
Successful helper execution and creation of the expected core artifact are the key signals.
