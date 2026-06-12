# Research: sources/llvm-project/lld/test/COFF/loadcfg.ll

## Purpose
Tests recognition and emission of the `_load_config_used` structure into the PE load-config directory.

## Important APIs and Data Structures
- Linker/test options visible in the file: `-o`, `/out:`, `/entry:main`, `/subsystem:console`, `-file-headers`.
- Named symbols under test include `_load_config_used`, `main`.
- COFF/PE sections or records referenced include `.obj`, `.exe`.
- The source uses LLVM IR definitions, globals, comdats, attributes, or module flags as the input API for LTO-oriented lld behavior.
- The relevant PE data structure is the load-config directory, including CFG tables such as GuardFidTable, GuardIatTable, longjmp, or EH continuation arrays.

## Control Flow
- The lit flow starts from LLVM IR or bitcode, using `llvm-as`, `opt`, or `llc` to produce LTO or native COFF inputs.
- `lld-link` is then invoked with the specific COFF options under test to produce an executable, DLL, import library, map, PDB, repro archive, or expected failure.
- The output is inspected with LLVM binary-analysis tools and matched with FileCheck prefixes embedded in the source.
- Observed FileCheck prefixes include `CHECK`, which partition success, warning, error, or architecture-specific expectations.

## Dependencies
- Tool dependencies named by this file: `lld-link`, `llvm-readobj`, `FileCheck`, `llvm-as`, `sed`.

## Integration Points
- Integrates with PE load-config emission and Control Flow Guard metadata collection from object sections and LTO outputs.
- Integrates the COFF driver with LLVM bitcode loading, LTO code generation, ThinLTO cache/output plumbing, and post-LTO symbol resolution.

## Risks
- The main risk is accidental drift between the focused lit scenario and the COFF driver behavior it is intended to lock down.

## Test and Build Signals
- The file contains 3 RUN directive(s); the first directive is `llvm-as -o %t.obj %s`.
- The file contains 2 FileCheck expectation line(s); representative checks include `CHECK: LoadConfigTableRVA: 0x2000`; `CHECK: LoadConfigTableSize: 0x70`.
- The test declares lit requirements: `; REQUIRES: x86`.
