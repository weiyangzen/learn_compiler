# Research: sources/linux/tools/testing/selftests/bpf/progs/btf__core_reloc_nesting___err_dup_incompat_types.c

## Purpose
Provides a compact BTF type fixture for the `nesting` CO-RE relocation family. The file declares one or more empty functions that take the target test struct by value, so the object carries the candidate BTF type layout used by user-space CO-RE relocation tests; variant `err_dup_incompat_types` is a negative CO-RE relocation fixture expected to exercise loader/verifier rejection paths.

## Important APIs/Data Structures
Sections: none declared in this file. Maps/data: no BPF map definition in this file. Functions/callbacks: `f1`, `f2`; BPF_PROG-style wrappers: 0. Globals and knobs: none declared in this file. Kernel/user visible structs or local type references: `core_reloc_nesting___err_dup_incompat_types__1`, `core_reloc_nesting___err_dup_incompat_types__2`. Helper/kfunc calls observed: none declared in this file.

## Control Flow
There is intentionally no runtime control flow beyond empty functions such as `f`, `f1`, or `f2`. The compile-time signature forces BTF emission for the named CO-RE type variant; the external relocation test drives all behavior by loading/relocating this object.

## Dependencies
Includes: `core_reloc_types.h`. Defined macros: none declared in this file. Test-loader annotations: none declared in this file. Build depends on external CO-RE type definitions supplied by the selftest suite.

## Integration Points
Integrated by the CO-RE relocation selftests as a target BTF object for `nesting`. The filename suffix encodes the scenario the user-space test selects, including incompatible or missing target variants.

## Risks
negative fixture must fail for the intended verifier/relocation reason, not for unrelated compile drift; file is easy to misread as dead code; removing empty functions can remove the BTF type under test

## Test/Build Signals
CO-RE relocation tests should report the expected pass/fail outcome for variant `err_dup_incompat_types`.
