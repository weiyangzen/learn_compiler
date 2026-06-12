# Research: sources/linux/tools/testing/selftests/bpf/sdt.h

## Purpose
This header provides SystemTap static probe definition macros. It emits no-op probe sites plus ELF note metadata that tools such as SystemTap and GDB can discover and patch.

## Important APIs/Data Structures
The public macro family is `STAP_PROBE`, `STAP_PROBEV`, `STAP_PROBEn`, and related provider/name variants. Internally it builds `_SDT_PROBE`, `_SDT_ASM_BODY`, operand templates, note names, argument descriptors, and optional semaphore references. It has separate assembler, C, and C++ paths for argument size and signedness.

## Control Flow
At compile time the macros stringify provider/name/argument metadata and emit inline assembly. In C/C++ mode `_SDT_PROBE` wraps assembly in a `do { ... } while (0)` block and emits both probe body and base note sections. In assembler mode it expands directly to assembly directives.

## Dependencies
It depends on GCC/Clang inline assembly constraints, architecture-specific operand formatting, `_SDT_ASM_SECTION_AUTOGROUP_SUPPORT`, optional `_SDT_HAS_SEMAPHORES`, and compiler builtins such as `__builtin_classify_type`.

## Integration Points
Programs include this header to place userspace static tracepoints. In this selftest tree it supports BPF/uprobe scenarios that consume SDT notes.

## Risks
Inline assembly constraints are architecture-sensitive. Large or complex probe arguments can trigger impossible reload errors unless `STAP_SDT_ARG_CONSTRAINT` is overridden. Incorrect argument encoding can make consumers decode probe arguments incorrectly.

## Test/Build Signals
Build success with generated `.note.stapsdt` sections is the primary signal. Functional validation comes from tools discovering the note and reading argument locations at probe sites.
