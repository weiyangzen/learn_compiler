# Research: sources/llvm-project/clang/test/OpenMP/target_map_codegen_hold.cpp

Source group: `group-005928-4bd7404ffa1b`
Grouped report: `Docs/researches/groups/group-005928-4bd7404ffa1b_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_hold.cpp`
Purpose: regression/codegen test for OpenMP target mapping with the extension modifier `ompx_hold`, checking both semantic acceptance and emitted IR for host/device fallback paths.

- Configuration: runs under `-fopenmp -fopenmp-extensions` for `powerpc64le` and `i386`, with and without `-DUSE`, and repeats through PCH (`-emit-pch` / `-include-pch`).
- Important symbols: `struct ST`, `explicit_maps_single(int)`, `ST::test_present_members()`, global check targets `@.offload_sizes*` and `@.offload_maptypes*`.
- Core behavior: verifies map flag composition for mixed struct-member mappings, especially propagation of `OMPX_HOLD` onto the containing aggregate entry when only some members use `ompx_hold`; also checks `always close ompx_hold tofrom: a`.
- IR integration role: checks host-side construction of base pointer / pointer / size / mapper arrays, packaging into `__tgt_kernel_arguments`, calls to `__tgt_target_kernel`, and generated outlined fallback/device entrypoints.
- Key dependency surface: Clang OpenMP codegen, OpenMP offload runtime ABI (`__tgt_target_kernel`), target-specific pointer arithmetic differences (`ptrtoaddr` to `i64` vs `i32` then `zext`).
- Risks: this test is brittle by design around exact maptype bit patterns (`0x2000`, `0x2427`, member-of encodings) and ABI field ordering; any change in flag lowering or outlined-function signature shape will break checks.
- Study notes: `USE` toggles whether the outlined regions actually capture mapped variables as kernel arguments; without `USE`, the regions collapse to empty kernels, which is why fallback/device functions only take the dynamic pointer.
