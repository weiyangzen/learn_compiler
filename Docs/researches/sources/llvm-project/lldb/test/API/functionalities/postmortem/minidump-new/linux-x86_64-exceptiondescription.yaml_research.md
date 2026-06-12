# Research: sources/llvm-project/lldb/test/API/functionalities/postmortem/minidump-new/linux-x86_64-exceptiondescription.yaml

## Purpose
This YAML minidump fixture describes an x86_64 Linux process, modules, exception data, memory, and thread context for MinidumpNew tests. The file has 37 source lines and belongs to the focused `group_006165` LLDB functionality/postmortem subset.

## Important APIs/data structures
Top-level YAML keys include Streams. Document markers: 1. YAML/object tags include minidump. Core/minidump-relevant records include Streams. Architecture/triple clues include AMD64.

## Control Flow
The file is data, not executable code. The surrounding Python tests call `yaml2obj` to convert it into an object, core, shared library, or minidump; LLDB then loads that artifact and validates metadata, memory, registers, modules, or exception state encoded by the YAML records.

## Dependencies
This file depends on LLVM `yaml2obj` fixture conversion, core/minidump loading support. It is intentionally coupled to the path-local LLDB API test layout and generated build artifacts.

## Integration Points
Integration point: the LLDB API test runner discovers the Python test, Makefile, script, or YAML fixture by directory convention and uses build artifacts from the same test directory. It integrates through `yaml2obj` conversion before `SBTarget.LoadCore` or module loading.

## Risks
Small structural edits can silently change binary offsets, stream ordering, register encodings, or module UUID matching behavior after `yaml2obj` conversion.

## test/build signals
Successful `yaml2obj` conversion and subsequent `LoadCore`/module-load assertions are the key signals.
