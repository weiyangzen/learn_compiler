# Research: sources/linux/drivers/crypto/ccp/platform-access.c

## Purpose
Implements the PSP platform-access transport layer: a mailbox-based request path for structured platform messages and a separate doorbell path for simple command/result exchanges. It is the common communication substrate used by HSTI and some DBC platforms.

## Important APIs/Data Structures
- `psp_send_platform_access_msg()` sends a `struct psp_request` through platform-access mailbox registers.
- `psp_ring_platform_doorbell()` sends a doorbell message and optionally returns a raw PSP status code.
- `platform_access_dev_init()` and `platform_access_dev_destroy()` manage `struct psp_platform_access_device`.
- Internal helpers `check_recovery()` and `wait_cmd()` encode hardware mailbox readiness checks.

## Control Flow
- Initialization stores per-platform register offsets from `psp->vdata->platform_access` and initializes separate mutexes for mailbox and doorbell traffic.
- `psp_send_platform_access_msg()` validates the master PSP and required registers, acquires `mailbox_mutex`, checks recovery mode, waits for mailbox readiness, writes the physical address of the request buffer, rings the command, waits for completion, verifies that the response corresponds to the same buffer address, then converts nonzero firmware status into `-EIO`.
- `psp_ring_platform_doorbell()` similarly serializes access with `doorbell_mutex`, waits for readiness, writes the message into the command register, rings the button register, waits again, and returns `-EIO` plus the raw result code on firmware error.

## Dependencies
- Depends on `platform-access.h` and PSP core state (`psp_get_master_device()`, `psp_device`, vdata register offsets).
- Uses bitfield macros from `linux/psp-platform-access.h` and MMIO poll helpers from `linux/iopoll.h`.
- Exports symbols used by other CCP/PSP submodules.

## Integration Points
- Consumed by `hsti.c` and `dbc.c`.
- Only operates on the current PSP master device, so topology/master selection in `sp-dev.c` and `sp-pci.c` directly affects all callers.
- The request buffer is expected to be physically addressable by firmware via `__psp_pa(req)`.

## Risks
- Address verification after completion is important: without it, another agent using the mailbox could cause cross-talk; this file treats mismatches as `-EBUSY`.
- Recovery-mode detection and timeouts are conservative; platforms stuck in recovery or never reasserting readiness make higher-level features disappear.
- Returning `-EIO` for firmware status pushes decoding into callers, which is correct but easy to mishandle.

## Test/Build Signals
- `EXPORT_SYMBOL`/`EXPORT_SYMBOL_GPL` mark this as an internal service API for other driver units.
- Runtime signals include debug hex dumps of request/response payloads and explicit logs for mailbox recovery and timeout cases.
- Build usefulness depends on `psp_vdata->platform_access` register definitions being present for the target hardware.
