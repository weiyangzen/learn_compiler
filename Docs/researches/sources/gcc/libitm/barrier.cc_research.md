# Research: sources/gcc/libitm/barrier.cc

## Purpose
Hosts part of the ABI dispatch layer for transactional load/store and memtransfer barriers, with a specific helper for `memmove` overlap validation. It is a small but central boundary file because it materializes the public barrier entry points through macro expansion.

## Important APIs/Data Structures
The explicit function is `abi_dispatch::memmove_overlap_check(void *dst, const void *src, size_t size, ls_modifier dst_mod, ls_modifier src_mod)`. The macro `CREATE_DISPATCH_FUNCTIONS(GTM::abi_disp()->, )` generates a family of exported barrier functions that forward through the current dispatch object.

## Control Flow
`memmove_overlap_check` only performs a real overlap test when one side is transactional and the other is nontransactional. In that mixed case it raises `GTM_fatal` on overlap; otherwise it returns whether the caller may proceed without the special mixed-mode rejection.

## Dependencies
Includes `libitm_i.h` and relies on `abi_dispatch`, `ls_modifier`, `GTM_fatal`, and the dispatch-generation macros from the broader libitm headers. The generated functions integrate with whatever dispatch instance `abi_disp()` currently exposes.

## Integration Points
This is part of the compiler-visible ITM ABI surface for memory barriers. Runtime selection done in `beginend.cc` and target-specific TLS accessors ultimately controls which dispatch implementation receives the barrier calls instantiated here.

## Risks
The mixed transactional/nontransactional overlap rule is easy to get wrong semantically because ordinary `memmove` normally allows overlap. If dispatch macros or `abi_disp()` setup drift, the generated barrier entry points can still compile while routing to the wrong execution method.

## Test/Build Signals
Tests should exercise overlapping and non-overlapping `memmove` across transactional and nontransactional modifiers. Build signals mainly involve macro expansion and dispatch symbol generation; breakage usually appears as missing ITM barrier exports or runtime fatal errors in mixed-mode cases.
