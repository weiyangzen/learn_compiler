# Research: sources/linux/drivers/net/ethernet/cavium/liquidio/response_manager.h

## Purpose

This header defines LiquidIO response-list data structures, response ordering constants, host/firmware request status codes, and response-manager public APIs.

## Important APIs/Data Structures

- `struct octeon_response_list` is a locked list head plus atomic pending count.
- Response-list indexes include ordered/unordered placeholders plus active soft-command lists: ordered, done, and zombie.
- Response ordering values distinguish ordered, unordered, and no-response requests.
- Driver and firmware status constants encode pending, timeout, interruption, invalid request, no memory, no IQ space, and firmware status values.
- Public APIs are `octeon_setup_response_list()`, `octeon_delete_response_list()`, and `lio_process_ordered_list()`.

## Control Flow

- Request submission and IQ completion classify response-bearing commands into the ordered soft-command list.
- The response manager processes ordered entries up to `MAX_ORD_REQS_TO_PROCESS` per invocation to avoid monopolizing CPU time.
- Done and zombie lists separate commands safe to free from commands that timed out while firmware may still DMA into their response buffers.

## Dependencies

- Requires Linux list, spinlock, and atomic types through the LiquidIO include chain.
- Depends on `struct octeon_device` and `struct octeon_soft_command` consumers in implementation files.
- Firmware status values are wrapped with `FIRMWARE_STATUS_CODE(status)` to distinguish firmware-originated errors from driver errors.

## Integration Points

- `request_manager.c` queues soft commands to response lists after Octeon fetches their descriptors.
- `octeon_nic.c` waits on response-manager completions for synchronous control commands.
- Teardown paths use response-list setup/delete and forced ordered-list processing to drain or time out outstanding commands.

## Risks

- Several list enum values are legacy or unused in the current files, so readers should not assume all lists are active paths.
- Status values are part of a host/firmware contract; changing them can break callers that test exact codes.
- `MAX_ORD_REQS_TO_PROCESS` limits one polling pass but can delay completions under heavy response bursts.

## Test/Build Signals

- Build signal: enum/list constants must remain consistent with array sizing in `struct octeon_device`.
- Runtime signal: pending counts on ordered/done/zombie lists reflect command lifecycle.
- Failure signal: nonzero firmware-major status codes or persistent pending counts identify firmware command failures or response processing stalls.
