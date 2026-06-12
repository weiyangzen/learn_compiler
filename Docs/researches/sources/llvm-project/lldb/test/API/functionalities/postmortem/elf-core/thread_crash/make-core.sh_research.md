# Research: sources/llvm-project/lldb/test/API/functionalities/postmortem/elf-core/thread_crash/make-core.sh

## Purpose
This shell helper runs the multithreaded crash fixture and captures the ELF core file used by the thread postmortem test. The file has 64 source lines and belongs to the focused `group_006165` LLDB functionality/postmortem subset.

## Important APIs/data structures
Shell variables: OS. External/control commands observed: sysctl, echo, ulimit, rm, make.

## Control Flow
The script is run as a fixture-generation helper: it prepares the environment, launches or crashes the compiled test program as needed, captures a core artifact, and leaves that artifact for the API test to load. Error handling depends on shell exit status and host core-generation behavior.

## Dependencies
This file depends on core/minidump loading support, host shell and core-generation tools. It is intentionally coupled to the path-local LLDB API test layout and generated build artifacts.

## Integration Points
Integration point: the LLDB API test runner discovers the Python test, Makefile, script, or YAML fixture by directory convention and uses build artifacts from the same test directory. Referenced listed files: `sources/llvm-project/lldb/test/API/functionalities/postmortem/elf-core/thread_crash/main.mk`.

## Risks
Host core-pattern settings, permissions, and tool availability can make generated artifacts non-deterministic. FreeBSD-specific availability and kernel artifact permissions gate execution.

## test/build signals
Successful helper execution and creation of the expected core artifact are the key signals.
