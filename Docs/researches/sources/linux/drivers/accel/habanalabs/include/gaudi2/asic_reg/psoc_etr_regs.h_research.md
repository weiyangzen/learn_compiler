# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/psoc_etr_regs.h

## Purpose
This header is the MMIO address map for the Gaudi2 `PSOC_ETR` trace sink/router block. It enumerates the operational trace-buffer registers, formatter/flush controls, integration-test registers, lock/authentication state, and architectural identification registers.

## Important APIs/data structures
- The API is the `mmPSOC_ETR_*` macro set.
- Operational trace-buffer registers include `RSZ`, `STS`, `RRD`, `RRP`, `RWP`, `TRG`, `CTL`, `RWD`, `MODE`, `LBUFLEVEL`, `CBUFLEVEL`, `BUFWM`, `RRPHI`, `RWPHI`, `AXICTL`, `DBALO`, `DBAHI`, and `PSCR`.
- Formatter/flush state is handled by `FFSR` and `FFCR`.
- Integration/test visibility is provided by `ITMISCOP0`, `ITTRFLIN`, `ITATBDATA0`, `ITATBCTR2`, `ITATBCTR1`, `ITATBCTR0`, and `ITCTRL`.
- Access-control and architectural identity are covered by `CLAIMSET`, `CLAIMCLR`, `LAR`, `LSR`, `AUTHSTATUS`, `DEVID`, `DEVTYPE`, `PERIPHID*`, and `COMPID*`.

## Control flow
- The register order mirrors the expected use sequence: operational configuration at the front, formatter/flush control next, then integration/debug, then lock/identity registers at the tail.
- A trace session would typically program size/base/AXI policy, enable capture, monitor status and levels, then flush/stop and drain read pointers.
- Integration-mode usage is separate and likely only entered for low-level validation.
- Architectural ID and lock registers support discovery and secure access rather than steady-state trace operation.

## Dependencies
- The file is designed to be used with `psoc_etr_masks.h`.
- It depends on external trace-control logic that understands how to sequence trace capture, flushes, and lock handling.
- It also assumes platform support for mapping this MMIO range into driver-visible space.

## Integration points
- This file integrates with Gaudi2 platform tracing and debug tooling.
- `AXICTL` and buffer base registers connect the trace sink to system memory configuration.
- Lock/authentication and architectural ID registers integrate it with secure-debug and device-discovery infrastructure.
- The integration-test registers suggest coordination with validation or manufacturing-level tooling beyond normal runtime use.

## Risks
- Operational and architectural registers share the same namespace, which increases the chance of using the wrong register family in generic helpers.
- Pointer and size programming errors can produce silent trace loss rather than immediate functional faults.
- Because the map exposes both control and status, accidental writes to status-adjacent registers are a real integration hazard.
- This file does not carry field widths, so any caller that does not also use the masks file risks malformed writes.

## Test/build signals
- The map is compact and internally coherent, with clear clustering of operational, integration, and ID registers.
- The header is compile-safe and machine-generated.
- There are no embedded tests. Real validation would include trace session start/stop, trigger/full handling, formatter flush completion, and readback of standard architectural IDs.
- Successful pairing with the masks file is the main static signal available in the listed sources.
