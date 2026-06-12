# Research: sources/linux/drivers/clk/meson/clk-phase.h

## Purpose
Declares the public register-description structures for Meson phase-capable clocks and exposes the three corresponding `clk_ops` tables. The header supports simple phase clocks plus two audio-oriented variants that need synchronized or inverted companion bits.

## Important APIs/Data Structures
- `struct meson_clk_phase_data`: single phase field `ph`.
- `struct meson_clk_triphase_data`: three synchronized phase fields `ph0`, `ph1`, and `ph2`.
- `struct meson_sclk_ws_inv_data`: one phase field plus a word-select/inversion field `ws`.
- `extern const struct clk_ops meson_clk_phase_ops`, `meson_clk_triphase_ops`, and `meson_sclk_ws_inv_ops`: runtime implementations supplied by `clk-phase.c`.

## Control Flow
The header itself is declarative only:
1. A SoC or subsystem clock file chooses the appropriate structure for its hardware layout.
2. It fills the `struct parm` descriptors and binds the instance to one of the exported ops tables.
3. `clk-phase.c` later interprets those descriptors to synchronize fields and translate between degrees and register values.

## Dependencies
- `<linux/clk-provider.h>` for the CCF types.
- `parm.h` for register-field metadata.
- `clk-phase.c` for the actual algorithms.

## Integration Points
- Used by Meson audio or interface clocks that expose phase controls through CCF.
- The header is the contract between topology-description files and the reusable phase helpers.
- The three structure flavors allow the same subsystem to represent distinct synchronization rules without changing the generic API surface.

## Risks
- The header does not encode semantic constraints beyond field names, so misuse is easy if callers pick the wrong structure for the underlying hardware.
- Divergent widths or register locations across synchronized fields are technically representable but may produce odd behavior in the implementation.

## Test/Build Signals
- Build coverage comes from inclusion in Meson clock-controller files and successful linkage with the exported ops tables.
- Runtime signals are phase readback correctness and stable audio/interface timing in consumers.
