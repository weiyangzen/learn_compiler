# Research: sources/linux/drivers/tee/optee/optee_trace.h

## Purpose
`optee_trace.h` defines tracepoints for OP-TEE SMC invocation begin/end events. It lets developers observe register arguments and return values around secure monitor calls.

## Important APIs/Data Structures
The trace events are `optee_invoke_fn_begin` and `optee_invoke_fn_end`. They record a pointer to `struct optee_rpc_param`, copy eight 32-bit call arguments for begin, and copy four SMCCC return registers for end.

## Control Flow
The header contributes tracepoint definitions when included with `CREATE_TRACE_POINTS` in `smc_abi.c`. Runtime control is in the tracing framework: calls to `trace_optee_invoke_fn_begin()` and `trace_optee_invoke_fn_end()` emit events when enabled.

## Dependencies
It depends on Linux tracepoint infrastructure, ARM SMCCC result layout, and `optee_private.h` for `struct optee_rpc_param`.

## Integration Points
`smc_abi.c` includes this header and traces each SMC/HVC invocation in `optee_smc_do_call_with_arg()`. The Makefile adds `-I$(src)` for trace include resolution.

## Risks
Trace payloads expose low-level call arguments and pointers, so enabling them can reveal sensitive debugging information. The `BUILD_BUG_ON` checks assume `struct optee_rpc_param` and `struct arm_smccc_res` are at least as large as copied arrays.

## Test/Build Signals
Build signals include successful trace header generation and no duplicate trace system definitions. Runtime signals are visible events under ftrace/perf when OP-TEE SMC calls are made and the tracepoints are enabled.
