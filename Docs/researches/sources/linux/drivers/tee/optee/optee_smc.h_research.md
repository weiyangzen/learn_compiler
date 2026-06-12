# Research: sources/linux/drivers/tee/optee/optee_smc.h

## Purpose
`optee_smc.h` defines the raw SMCCC/SMC ABI used by the OP-TEE SMC transport. It provides function IDs, return codes, capability bits, register result layouts, RPC return encodings, shared-memory cache calls, async notification calls, and protected-memory config calls.

## Important APIs/Data Structures
Important macros include `OPTEE_SMC_CALL_WITH_ARG`, `OPTEE_SMC_CALL_WITH_RPC_ARG`, `OPTEE_SMC_CALL_WITH_REGD_ARG`, `OPTEE_SMC_GET_SHM_CONFIG`, `OPTEE_SMC_EXCHANGE_CAPABILITIES`, `OPTEE_SMC_ENABLE/DISABLE_SHM_CACHE`, `OPTEE_SMC_GET_THREAD_COUNT`, async notification calls, and RPC return helpers. Result structures model SMCCC register returns for revision, SHM config, capabilities, cache disable, and protected-memory config.

## Control Flow
The header has no C execution flow. `smc_abi.c` uses these definitions to probe OP-TEE, choose dynamic or static SHM, enter normal calls, interpret RPC returns, manage secure-thread limits, enable async notifications, and configure protected memory.

## Dependencies
It depends on ARM SMCCC constants, bitops, and OP-TEE message constants from `optee_msg.h`.

## Integration Points
Only the SMC ABI path should use this header directly. It is synchronized with OP-TEE secure-world firmware and the platform device's `method` property that chooses SMC or HVC invocation.

## Risks
Numeric values are ABI-stable. A wrong function ID, capability bit, or RPC return interpretation can prevent probe, break calls, leak shared memory, or hang secure-world thread scheduling. The RPC resume registers must be preserved exactly as documented.

## Test/Build Signals
Runtime signals include API UID/revision match, capability exchange, thread-count query, shared-memory config discovery, SMC/HVC call success, RPC allocation/free and command handling, async notification interrupts, and protected-memory config availability.
