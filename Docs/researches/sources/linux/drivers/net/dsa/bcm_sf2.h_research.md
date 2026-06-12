# Research: sources/linux/drivers/net/dsa/bcm_sf2.h

## Purpose
`bcm_sf2.h` is the private interface for the Broadcom SF2 DSA driver. It defines the driver-private state, hardware parameter/cache structures, MMIO helpers, interrupt-mask helpers, and the cross-file prototypes used by the core SF2 driver and the CFP classifier implementation.

## Important APIs and data structures
- `struct bcm_sf2_hw_params` stores detected revisions, port/GPHY counts, and selected hardware capability flags.
- `struct bcm_sf2_port_status` caches each DSA port's PHY interface mode, link state, and enabled state.
- `struct bcm_sf2_cfp_priv` owns the CFP mutex, used/unique rule bitmaps, rule count, and software rule list.
- `struct bcm_sf2_priv` is the central private state: mapped register bases, reset/clock handles, register offset indirection, IRQ state, B53 device pointer, MDIO buses, port masks, WoL mask, and CFP context.
- `bcm_sf2_to_priv()` converts from `struct dsa_switch` through the B53 private pointer.
- `core_readl()/core_writel()`, `reg_readl()/reg_writel()`, generated `intrl2_*`, `fcb_*`, and `acb_*` accessors, and generated `core_readq()/core_writeq()` hide register-window layout details.
- Prototypes expose CFP/RXNFC services implemented in `bcm_sf2_cfp.c`.

## Control flow
The header has no runtime flow by itself, but its inline helpers are on the hot paths of probe, DSA setup, phylink, interrupt handling, CFP programming, and B53 register access. `bcm_sf2_mangle_addr()` shifts core offsets by `core_reg_align` for variants that require aligned addressing. The 64-bit access macro writes or reads latched high/low halves using `REG_DIR_DATA_*` under `indir_lock`. `SWITCH_INTR_L2()` produces mask clear/set helpers that update cached IRQ masks and hardware mask registers together.

## Dependencies
The header depends on Linux platform, I/O, spinlock, mutex, MII, ethtool, reset, VLAN, and bit operations APIs; DSA core definitions; local `bcm_sf2_regs.h`; and B53 private structures. It assumes `CFP_NUM_RULES` and register identifiers are available from `bcm_sf2_regs.h`.

## Integration points
- Included by both `bcm_sf2.c` and `bcm_sf2_cfp.c`.
- Gives B53-backed DSA code a stable way to recover SF2-private state.
- Defines register helper conventions used consistently by SF2 core, interrupt, CFP, and ACB/FCB code.
- Declares the CFP functions that are inserted into DSA ethtool statistics and RXNFC operations by `bcm_sf2.c`.

## Risks
- `DECLARE_BITMAP(used, CFP_NUM_RULES)` and `unique` are fixed to the maximum register constant, while runtime `priv->num_cfp_rules` may be smaller; code must consistently use the runtime bound.
- The 64-bit latch helper provides relative atomicity only among users of `indir_lock`; any bypass can corrupt high/low pairs.
- Register offset indirection assumes every enum value used by `reg_readl()` is initialized for the active compatible.
- IRQ mask helpers rely on cached masks staying synchronized with hardware across reset and suspend/resume.

## Test/build signals
Header build signals come from compiling `bcm_sf2.c` and `bcm_sf2_cfp.c` together with B53 and DSA enabled. Useful checks include sparse/compile validation of inline MMIO pointer arithmetic, lockdep coverage around `indir_lock` and CFP mutex usage, and runtime reads/writes of core, reg, intrl2, fcb, and acb windows on all supported OF variants.
