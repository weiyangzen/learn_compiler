# Research: sources/llvm-project/libc/shared/rpc_dispatch.h

## Purpose
Provides typed client/server function-call dispatch on top of the raw RPC port protocol, including tuple serialization and pointer argument marshalling.

## Important APIs/Data Structures
Important templates are `tuple_bytes`, `is_marshalled_ptr_v`, `marshalled_index_v`, `MarshalledState`, `prepare_arg(s)`, `finish_arg(s)`, `dispatch<OPCODE, Fn>`, and `invoke<NUM_LANES>`.

## Control Flow
Client dispatch opens a port, sends pointed-to data for marshallable pointer arguments, packs scalar arguments into byte arrays, receives pointer copy-backs, then receives the return value. Server invoke receives pointer payloads, unpacks argument bytes per lane, applies the function, sends modified pointer data, and returns results.

## Dependencies
Includes `rpc.h` and `rpc_util.h`; assumes `malloc` and `free` are available on the server side; depends on the freestanding tuple, array, span, type-trait, and apply helpers from `rpc_util.h`.

## Integration Points
Bridges high-level libc function wrappers to host/server implementations without handwritten packet protocols for every function.

## Risks
Marshalling assumes trivial constructibility/copyability and treats `const char *` as a C string. Pointer copying is per argument and can be inefficient; incorrect size inference for spans or strings will corrupt protocol state.

## Test/Build Signals
Compiled where typed RPC dispatch is included. Static assertions on argument count and trivial types provide build-time signals; runtime coverage should include pointer, span, string, void-return, and non-void-return dispatch cases.
