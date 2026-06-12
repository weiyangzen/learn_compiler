# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/psoc_etr_regs.h

## Purpose
This auto-generated header defines the register map for the Gaudi `PSOC_ETR` block, which by naming matches an Embedded Trace Router. It exposes buffer, formatter/flush, AXI, claim/lock, and CoreSight-style identification registers for trace export.

## Important APIs/Data Structures
The file consists entirely of absolute-address macros.

Register families visible in the file:
- Buffer and ring state: `RSZ`, `STS`, `RRD`, `RRP`, `RWP`, `TRG`, `CTL`, `RWD`, `MODE`, `LBUFLEVEL`, `CBUFLEVEL`, `BUFWM`, `RRPHI`, `RWPHI`.
- AXI target configuration: `AXICTL`, `DBALO`, and `DBAHI`.
- Formatter/flush control: `FFSR`, `FFCR`, and `PSCR`.
- Integration test and trace plumbing: `ITMISCOP0`, `ITTRFLIN`, `ITATBDATA0`, `ITATBCTR*`, and `ITCTRL`.
- Locking and identity: `CLAIMSET`, `CLAIMCLR`, `LAR`, `LSR`, `AUTHSTATUS`, `DEVID`, `DEVTYPE`, `PERIPHID*`, and `COMPID*`.

No functions, types, or field masks are present.

## Control Flow
The header has no executable logic. The implied trace configuration flow is:
1. Unlock or claim the block if required.
2. Program destination buffer size/base and AXI behavior.
3. Configure router mode and control registers.
4. Monitor buffer fill levels and flush/formatter state during capture.
5. Read identification registers for discovery or debug tooling.

That flow is inferred from conventional ETR naming and the register families present.

## Dependencies
- C preprocessor support.
- MMIO read/write primitives.
- External knowledge of field encodings and expected sequencing.

The header is otherwise self-contained.

## Integration Points
Likely integration points:
- Trace/debug infrastructure in the PSOC or Gaudi platform support code.
- Low-level debug tooling that validates CoreSight identity registers.
- Crash or telemetry paths that flush trace buffers and inspect fill levels.

These are inferences based on the `ETR` name and standard register naming conventions.

## Risks
- Trace blocks are often security-sensitive; misuse of lock/auth registers can leave debug paths inaccessible or unexpectedly open.
- Buffer pointer and size registers must stay coherent or trace capture can overrun or stall.
- Because only absolute addresses are defined, any caller-side field mistakes will not be caught at compile time.
- Identity and integration-test registers sit beside operational registers, so accidental writes to the wrong family are possible.

## Test/Build Signals
- Build signal: includers can compile against a stable macro set for the ETR block.
- Static signal: the register naming matches a standard trace-router pattern, which suggests the auto-generated map is internally organized.
- Runtime signal: useful verification would involve trace capture, flush behavior, AXI writeout, and ID-register reads on real hardware.
- No unit-testable software logic exists in this header.
