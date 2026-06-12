# Research: sources/linux/drivers/firmware/arm_scmi/transports/smc.c

## Purpose
`smc.c` implements the SCMI SMC/HVC transport, using ARM SMCCC calls as the doorbell and SCMI shared memory for command/response payloads.

## Important APIs/Data Structures
`struct scmi_smc` stores optional completion IRQ, SCMI channel info, shmem pointer, IO ops, mutex or atomic inflight token, SMCCC function ID, optional shmem page/offset parameters, and optional Qualcomm capability ID.

Lock helpers switch between mutex mode and atomic busy-wait mode under `CONFIG_ARM_SCMI_TRANSPORT_SMC_ATOMIC_ENABLE`.

`scmi_smc_ops` implements setup/free, send, mark-txdone, and response fetch.

`scmi_smc_desc` marks synchronous commands completed on SMCCC return and advertises atomic capability when configured.

## Control Flow
Setup supports only TX channels. It maps shmem, reads `arm,smc-id`, optionally extracts Qualcomm capability ID from the last 8 bytes of shmem, optionally derives shmem page/offset for `arm,scmi-smc-param`, and requests an optional `a2p` IRQ. Without an IRQ, completion is polled/no-completion-IRQ style.

Sending acquires the channel lock, writes shmem, invokes SMCCC with either capability ID or page/offset parameters, and returns `-EOPNOTSUPP` only for nonzero SMCCC result. The lock is released in `mark_txdone()` after the core has fetched the response.

## Dependencies
The file depends on ARM SMCCC, OF IRQ/address parsing, platform driver support, atomics/mutexes, SCMI shared-memory core ops, and the SCMI transport core.

## Integration Points
It binds to `arm,scmi-smc`, `arm,scmi-smc-param`, and `qcom,scmi-smc`. The SCMI core uses the transport descriptor for shmem-backed SCMI exchanges through secure monitor calls.

## Risks
Atomic mode uses busy waiting and must be matched to clients that can tolerate it. The shmem address parameter scheme limits addresses to the documented page/offset representation. Qualcomm capability extraction assumes firmware placed the capability ID at the end of shmem. Nonzero SMCCC return is collapsed to `-EOPNOTSUPP`.

## Test/Build Signals
Build with `CONFIG_ARM_SCMI_TRANSPORT_SMC`, including atomic enabled/disabled variants. Runtime signals include successful shmem mapping, `arm,smc-id` parsing, optional IRQ registration, response availability immediately after SMCCC return for synchronous commands, and no lock leakage after errors.
