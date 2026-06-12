# Research: sources/linux/drivers/tee/optee/Makefile

## Purpose
`Makefile` defines the OP-TEE kernel object composition. It builds a single `optee.o` module/built-in from common, SMC, FF-A, RPC, supplicant, notification, device, and protected-memory source files.

## Important APIs/Data Structures
The key build variables are `obj-$(CONFIG_OPTEE) += optee.o` and `optee-objs += ...`. `CFLAGS_smc_abi.o := -I$(src)` lets the tracing framework resolve `optee_trace.h` for `smc_abi.o`.

## Control Flow
Kbuild evaluates `CONFIG_OPTEE`; if enabled, it compiles all listed object files into `optee.o`. Both SMC and FF-A ABI files are always part of the object, with runtime registration and compile-time reachability checks deciding which ABI binds.

## Dependencies
It depends on the Linux kbuild object aggregation model and on source files named in `optee-objs`.

## Integration Points
This file connects `Kconfig` selection to all OP-TEE driver implementation units. It also supports tracepoint generation for the SMC ABI by adding the source directory include path.

## Risks
Dropping a file from `optee-objs` can leave unresolved symbols or silently remove an ABI feature. Removing the SMC-specific include path can break tracepoint header discovery. Building both ABI implementations means missing optional framework guards can surface even on systems that use only one transport.

## Test/Build Signals
Build signals are successful `optee.o` linkage, tracepoint generation for `smc_abi.o`, and modpost coverage for both platform and FF-A driver registration symbols.
