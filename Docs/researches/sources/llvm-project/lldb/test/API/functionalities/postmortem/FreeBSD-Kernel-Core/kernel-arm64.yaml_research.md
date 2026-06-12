# Research: sources/llvm-project/lldb/test/API/functionalities/postmortem/FreeBSD-Kernel-Core/kernel-arm64.yaml

## Purpose
This YAML object description materializes a FreeBSD kernel executable image for kernel vmcore tests. The file has 120 source lines and belongs to the focused `group_006165` LLDB functionality/postmortem subset.

## Important APIs/data structures
Top-level YAML keys include FileHeader, Sections, Symbols. Document markers: 1. YAML/object tags include ELF. Core/minidump-relevant records include Sections. Architecture/triple clues include EM_AARCH64.

## Control Flow
The file is data, not executable code. The surrounding Python tests call `yaml2obj` to convert it into an object, core, shared library, or minidump; LLDB then loads that artifact and validates metadata, memory, registers, modules, or exception state encoded by the YAML records.

## Dependencies
This file depends on LLVM `yaml2obj` fixture conversion. It is intentionally coupled to the path-local LLDB API test layout and generated build artifacts.

## Integration Points
Integration point: the LLDB API test runner discovers the Python test, Makefile, script, or YAML fixture by directory convention and uses build artifacts from the same test directory. It integrates through `yaml2obj` conversion before `SBTarget.LoadCore` or module loading.

## Risks
Small structural edits can silently change binary offsets, stream ordering, register encodings, or module UUID matching behavior after `yaml2obj` conversion. FreeBSD-specific availability and kernel artifact permissions gate execution.

## test/build signals
Successful `yaml2obj` conversion and subsequent `LoadCore`/module-load assertions are the key signals.
