# Research: sources/gcc/libitm/config/x86/x86_avx.cc

## Purpose
Implements AVX-width transactional load/store barrier wrappers for `_ITM_TYPE_M256`. It adapts the generic dispatch-based memtransfer machinery to 256-bit vector types while tolerating toolchains whose assembler cannot directly assemble AVX mnemonics.

## Important APIs/Data Structures
Defines or redefines `_ITM_TYPE_M256`, uses macro adapters `RETURN`, `STORE`, `OUTPUT`, and `INPUT`, and expands `CREATE_DISPATCH_FUNCTIONS_T_MEMCPY(M256, GTM::abi_disp()->, )`. It also exports `_ITM_LM256`, which routes to `GTM_LB`.

## Control Flow
When `HAVE_AS_AVX` is available, the wrappers pass and return native 256-bit vector values. Otherwise the file falls back to byte-encoded AVX moves in inline assembly so it can still marshal a 256-bit temporary around the dispatch-based memtransfer call without requiring AVX assembler syntax support.

## Dependencies
Includes `config.h`, `libitm_i.h`, and `dispatch.h`. It depends on configure results from `acinclude.m4` for `HAVE_AS_AVX` and on the current `abi_dispatch` implementation selected through `abi_disp()`.

## Integration Points
This file extends the barrier ABI surface for AVX vector types, matching what instrumented x86 code may emit for transactional vector loads/stores. It also demonstrates how build-time feature detection and runtime dispatch are combined for SIMD support.

## Risks
The byte-encoded fallback is intentionally low-level and easy to break or misread. Since the implementation currently uses memcpy-style transfers rather than true vector-aware transactional semantics, performance rather than correctness is the likely tradeoff area.

## Test/Build Signals
Builds with and without AVX-capable assemblers should both succeed. Runtime tests should cover transactional vector loads/stores on AVX-capable x86 systems and verify that the wrapper symbols exist and route through the expected barrier paths.
