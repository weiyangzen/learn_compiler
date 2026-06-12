# Research: sources/linux/drivers/fpga/altera-freeze-bridge.c

## Purpose
- Implements an FPGA bridge driver for Altera freeze bridge controller IP.
- Freezes or unfreezes traffic across a fabric bridge during partial reconfiguration.

## Important APIs/Data Structures
- `struct altera_freeze_br_data` stores the device, CSR base address, and cached enable state.
- Register definitions cover status, control, illegal-request, and version CSRs plus freeze, reset, and unfreeze request/ack bits.
- `altera_freeze_br_br_ops` exposes FPGA bridge `enable_set` and `enable_show`.

## Control Flow
- Probe maps the CSR resource, validates the register version, initializes the cached state from status bits, and registers a bridge named `freeze`.
- Disabling calls `altera_freeze_br_do_freeze()`, verifies the bridge is currently unfrozen, writes `FREEZE_REQ`, waits for `FREEZE_REQ_DONE`, then writes `RESET_REQ`.
- Enabling clears control, verifies the bridge is frozen, writes `UNFREEZE_REQ`, waits for `UNFREEZE_REQ_DONE`, and clears control again.
- A shared ack polling helper checks illegal-request status while polling the requested completion bit and reports timeout or invalid transitions.
- Remove unregisters the FPGA bridge.

## Dependencies
- Depends on MMIO resources, platform/OF matching, delay polling, and FPGA bridge framework.
- Uses optional image-timeout fields from `bridge->info` for enable/disable timeout selection.

## Integration Points
- Compatible with `altr,freeze-bridge-controller` device-tree nodes.
- Can be attached to FPGA regions so traffic is isolated before and after dynamic reconfiguration.

## Risks
- Hardware state transitions are strict; freeze from an already-invalid state returns errors instead of forcing recovery.
- Timeout value defaults to zero when no image info is present, so callers must provide suitable timeout policy for slow hardware.
- Illegal-request handling clears one status bit and then rechecks; persistent illegal status indicates deeper sequencing issues.

## Test/Build Signals
- Build requires `CONFIG_ALTERA_FREEZE_BRIDGE`.
- Runtime signals include successful version validation, bridge registration, correct `enable` state reporting, and absence of timeout/illegal-request logs during reconfiguration.
