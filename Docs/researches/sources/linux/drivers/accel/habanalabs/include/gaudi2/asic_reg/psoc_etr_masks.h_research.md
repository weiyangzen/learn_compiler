# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/psoc_etr_masks.h

## Purpose
This header provides the bitfield definitions for the Gaudi2 `PSOC_ETR` block, which is an Embedded Trace Router/Trace Memory Controller style register bank. The fields cover trace-buffer sizing and pointers, capture control, watermarking, AXI attributes for trace writes, flush/trigger behavior, integration-test signals, lock/authentication state, and component identification registers.

## Important APIs/data structures
- The API is the `PSOC_ETR_<REGISTER>_<FIELD>_{SHIFT,MASK}` macro family.
- Trace-buffer runtime fields include `RSZ`, `STS`, `RRD`, `RRP`, `RWP`, `TRG`, `CTL`, `RWD`, `MODE`, `LBUFLEVEL`, `CBUFLEVEL`, `BUFWM`, `RRPHI`, and `RWPHI`.
- AXI write behavior is controlled through `AXICTL`, including protection bits, cache bits, scatter-gather mode, and write-burst length.
- Flush/formatter flow is represented by `FFSR`, `FFCR`, and `PSCR`.
- Integration-test and ATB signal visibility is exposed through `ITMISCOP0`, `ITTRFLIN`, `ITATBDATA0`, `ITATBCTR*`, and `ITCTRL`.
- Security and discoverability fields include `CLAIMSET`, `CLAIMCLR`, `LAR`, `LSR`, `AUTHSTATUS`, `DEVID`, `DEVTYPE`, `PERIPHID*`, and `COMPID*`.

## Control flow
- The file is declarative, but the fields imply a standard trace-buffer lifecycle.
- Software configures buffer size/base, AXI/write policy, mode, and watermarks before enabling capture via `CTL`.
- During runtime it monitors status, read/write pointers, and buffer levels, and may issue manual flushes or react to trigger/full events via `FFCR`/`FFSR`.
- Integration-mode fields provide a separate control/debug flow for manufacturing or low-level trace validation.
- Lock and claim registers imply an access-control flow around trace ownership and write authorization.

## Dependencies
- The masks depend on `psoc_etr_regs.h` for addresses.
- Correct use assumes a trace/coresight-style driver or platform code that understands ETR semantics such as formatter flush, ATB signal monitoring, and lock-access protocols.
- The identification fields rely on higher-level discovery code to interpret device/component IDs.

## Integration points
- This file integrates with platform tracing infrastructure rather than DMA or compute control.
- AXI control fields tie the trace sink into SoC memory/fabric policy.
- Trigger/flush and watermark fields connect it to trace session control and potentially to interrupt/polling logic elsewhere.
- The lock/authentication/claim groups make it part of secure debug and component-discovery flows.

## Risks
- Trace-control fields are stateful; enabling capture before buffer programming could corrupt trace collection.
- Write-pointer/read-pointer and high-byte fields are easy to mishandle if software assumes a simpler address model.
- The same file mixes operational registers and architectural ID/lock registers, so generic code must avoid writing the wrong category.
- Integration-test fields can be confused with production controls if register selection is sloppy.

## Test/build signals
- The header is structurally regular and compile-safe.
- Presence of full device-ID, auth, lock, and component-ID fields is a good signal that this is a complete architectural trace block map rather than a partial local extension.
- No tests are present. Practical validation would include enabling trace capture, verifying flush completion, checking buffer-level transitions, and confirming architectural IDs and lock behavior match expectations.
- The auto-generated banner again signals that correctness is expected to derive from the register database.
