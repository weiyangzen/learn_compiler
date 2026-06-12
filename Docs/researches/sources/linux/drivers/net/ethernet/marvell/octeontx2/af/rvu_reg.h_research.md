# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/rvu_reg.h

## Purpose

This header is the Admin Function register map for the Marvell OcteonTX2/CN10K/CN20K RVU networking blocks. It gives AF code symbolic offsets for RVU, NPA, NIX, NPC, CPT, LBK, SDP, RPM, CGX, MCS, and mailbox interrupt registers so driver logic can program hardware through `rvu_read64()` and `rvu_write64()` without embedding raw addresses at each call site.

## Important APIs/Data Structures

- The file is macro-only: it defines register offsets such as `RVU_AF_*`, `NPA_AF_*`, `NIX_AF_*`, `NPC_AF_*`, and block-specific interrupt/status registers.
- Indexed register macros, for example `RVU_AF_PFX_BAR4_ADDR(a)`, `NIX_AF_LFX_RX_STATX(a, b)`, and scheduler-level macros, encode the hardware stride and indexing scheme.
- W1S/W1C naming identifies write-one-to-set/write-one-to-clear registers and is important for interrupt and error handling.
- Constants such as mailbox offsets, LMT line registers, NIX stats registers, DWRR MTU registers, and MCS register families act as a shared ABI between AF code and the hardware register layout.

## Control Flow

There is no executable control flow. Runtime control flow is indirect: AF initialization, mailbox handlers, switch/representor setup, queue configuration, interrupt handling, and statistics paths include this header and select the appropriate macro for a register access. Register writes generally follow hardware sequencing in the caller, while this file supplies the address calculations.

## Dependencies

- Depends on common kernel integer and bit helpers through including code, though the header itself is mostly preprocessor definitions.
- Consumed by AF source files that know block addresses and by NIC-facing mailbox handlers that need AF-side register names.
- Closely paired with `rvu_struct.h`, which defines the memory context formats programmed through many of these register interfaces.

## Integration Points

- Integrates with `rvu_read64()`/`rvu_write64()` users throughout the AF driver.
- NPA and NIX admin queue setup uses the register map for AQ base, doorbell, status, and interrupt registers.
- NIX statistics and MCAM/switch paths use per-LF and per-entry offsets defined here.
- Mailbox and interrupt setup depend on RVU/PF/VF register offsets to signal between AF, PFs, and VFs.

## Risks

- Any incorrect offset or stride can silently program the wrong hardware register, which is high impact because most callers trust the macro values.
- Indexed macros mix shifts, ORs, and integer widths; missing `ull` or incorrect precedence could truncate or alias addresses on large indexes.
- Hardware generation differences are represented in shared names, so CN10K/CN20K-specific behavior must be handled by callers rather than assumed from a macro alone.
- W1S/W1C register confusion can leave interrupts masked, uncleared, or spuriously asserted.

## Test/Build Signals

- Build signal: all AF files including this header must compile without duplicate or missing macro definitions.
- Runtime signal: successful AF probe, mailbox interrupt delivery, NPA/NIX AQ initialization, and readable NIX LF statistics demonstrate that major register families are usable.
- Failure signal: probe timeouts, AQ completion failures, MCAM programming errors, or persistent interrupt storms often indicate a bad register offset or hardware-generation mismatch.
