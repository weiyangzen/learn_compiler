# Research: sources/linux/drivers/soc/qcom/qcom-pbs.c

## Purpose
This file implements the Qualcomm PBS client driver. It exposes helpers for client drivers to find a PBS device through device tree and trigger PMIC PBS RAM sequences through scratch registers and a software trigger bit.

## Important APIs/data structures
Exported APIs are `qcom_pbs_trigger_event()` and `get_pbs_client_device()`. `struct pbs_dev` stores the client device, parent regmap, mutex, optional device link, and base register offset. Key registers are `PBS_CLIENT_TRIG_CTL`, `PBS_CLIENT_SCRATCH1`, and `PBS_CLIENT_SCRATCH2`; `PBS_CLIENT_SCRATCH2_ERROR` marks a NACK/error state.

## Control flow
Probe allocates `pbs_dev`, gets the parent SPMI regmap, reads the `reg` property as the PBS base offset, initializes the mutex, and stores driver data. `get_pbs_client_device()` follows a client's `qcom,pbs` phandle, finds the platform device, gets its driver data, creates a supplier device link, drops the platform-device reference, and returns the PBS handle.

`qcom_pbs_trigger_event()` validates the bitmap and handle, serializes with `pbs->lock`, clears a prior error state if needed, then loops over each set bit. For each bit it clears the corresponding ACK bit, sets the request bit in scratch1, asserts the software trigger bit, waits for the ACK bit in scratch2, and clears request/ack bits. At the end it clears all requested bits from scratch1.

## Dependencies
The driver depends on OF platform devices, SPMI parent regmaps, regmap polling/update helpers, device links, mutexes, and the public `<linux/soc/qcom/qcom-pbs.h>` declaration for client use.

## Integration points
Client devices reference the PBS provider with `qcom,pbs`. The provider binds to `qcom,pbs` compatibles, typically as a child of an SPMI PMIC regmap provider. Client drivers use the returned `struct pbs_dev *` with `qcom_pbs_trigger_event()`.

## Risks
`qcom_pbs_wait_for_ack()` checks `val == 0xff` only after polling for an ACK bit; if the error value also contains the bit, it is treated as a NACK, but other unexpected bit combinations are accepted. The loop breaks on first per-bit failure, but the function still returns the final scratch1 cleanup write result, which can mask the original failure if cleanup succeeds. Device-link creation stores only one `pbs->link`, so multiple consumers overwrite that field, although autoremove supplier links still exist.

## Test/build signals
Build coverage should include SPMI/regmap and the Qualcomm PBS public header. Runtime signals include successful probe under a parent regmap, successful phandle lookup from a consumer, ACK bits appearing in scratch2 before timeout, NACK handling clearing scratch2, and client-visible failures for timeout, missing phandle, missing provider, or invalid zero bitmap.
