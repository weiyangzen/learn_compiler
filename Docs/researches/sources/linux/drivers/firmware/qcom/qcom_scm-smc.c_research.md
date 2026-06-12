# Research: sources/linux/drivers/firmware/qcom/qcom_scm-smc.c

## Purpose
This file implements the modern Qualcomm SCM transport using Arm SMCCC SMC calls. It handles register argument packing, extended argument buffers in TrustZone memory, Qualcomm's A6 SMCCC quirk, interrupted-call retries, waitqueue sleep/resume, busy retries, and return-value/error mapping.

## Important APIs/Data Structures
The main internal API is `__scm_smc_call()`, wrapped by `scm_smc_call()` in `qcom_scm.h`. `scm_get_wq_ctx()` is exported internally for the SCM IRQ waitqueue handler. `struct arm_smccc_args` stores up to eight register arguments. Constants define the number of direct register arguments, the extended argument range, and retry timing for `QCOM_SCM_V2_EBUSY`.

## Control Flow
`__scm_smc_call()` builds an SMCCC call value from call type, SMC32/SMC64 convention, owner, service, and command. It places the first arguments in registers and, when more are needed, allocates an extended argument array from the SCM TZMem pool and passes its physical address. It then calls `__scm_smc_do()`.

Atomic calls directly invoke the quirk-aware SMC loop. Non-atomic calls take `qcom_scm_lock`, call the waitqueue-aware loop, and retry `QCOM_SCM_V2_EBUSY` after sleeps up to a fixed limit. Waitqueue handling detects `QCOM_SCM_WAITQ_SLEEP`, waits for the completion corresponding to the firmware waitqueue context, then resumes the secure call with `QCOM_SCM_WAITQ_RESUME`.

## Dependencies
The transport depends on Arm SMCCC, the Qualcomm A6 quirk, TZMem allocation for extended arguments, SCM waitqueue completions implemented in `qcom_scm.c`, mutex serialization, and shared constants/error mapping from `qcom_scm.h`.

## Integration Points
`qcom_scm.c` uses this transport for `SMC_CONVENTION_ARM_32` and `SMC_CONVENTION_ARM_64`. The waitqueue path integrates with `qcom_scm_irq_handler()`, which fetches pending waitqueue contexts and completes sleepers.

## Risks
Extended arguments require an initialized TZMem pool; early calls without a pool fail. Atomic calls cannot sleep and therefore cannot service waitqueue sleeps or busy retries. The waitqueue protocol depends on firmware returning valid contexts and on the IRQ path completing them. Argument type/endianness mistakes can cause secure firmware to reject calls or access wrong buffers.

## Test/Build Signals
Build is covered by `CONFIG_QCOM_SCM`. Runtime signals include the logged SCM convention, successful multi-argument SCM calls, absence of repeated `QCOM_SCM_V2_EBUSY` failures, and correct operation of waitqueue-backed SCM calls when firmware sleeps and resumes.
