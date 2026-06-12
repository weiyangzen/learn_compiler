# Research: sources/llvm-project/compiler-rt/lib/profile/InstrProfilingMerge.c

## Purpose
This file implements in-process merging of raw profile data already loaded in memory. It validates compatibility, computes a load-module signature, and merges counters, bitmaps, and value-profile records into current process state.

## Important APIs/Data Structures
Important APIs include `lprofGetLoadModuleSignature`, `__llvm_profile_check_compatibility`, and `__llvm_profile_merge_from_buffer`. It defines the global `VPMergeHook`. It uses `__llvm_profile_header`, `__llvm_profile_data`, `ValueProfData`, `VTableProfData`, and value-kind metadata from `InstrProfData.inc`.

## Control Flow
Compatibility first validates header magic, version, data/counter/bitmap/name sizes, value-kind range, profile size, and per-function identity fields. Merge rejects temporal profiles, locates serialized data/counter/bitmap/name/value-profile sections, then adds counters or combines byte coverage counters, ORs bitmap bytes, and delegates value-profile merging through `VPMergeHook`.

## Dependencies
The file depends on `InstrProfiling.h`, `InstrProfilingInternal.h`, and generated value-profile data definitions. It calls section-boundary functions and size helpers from other profile files.

## Integration Points
`InstrProfilingFile.c` uses this file when online merging existing raw profile files. `%m` filename patterns and file-object merging depend on compatibility and merge behavior here.

## Risks
Raw buffer parsing uses pointer arithmetic and must guard against overflow and out-of-range sections. Runtime merging does not support temporal profiles. Value-profile address merging assumes compatible fixed-base loading when runtime addresses are present.

## Test/Build Signals
Important signals include successful online merge of structurally compatible `.profraw` files and rejection of mismatched or truncated profiles without corrupting current counters.
