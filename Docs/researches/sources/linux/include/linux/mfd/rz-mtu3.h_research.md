# Research: sources/linux/include/linux/mfd/rz-mtu3.h

## Purpose
This header defines the Renesas RZ MTU3 multi-function timer channel model, register offsets, and exported access helpers for timer/PWM/counter children.

## Important APIs and Data Structures
The dominant symbol family is `RZ_MTU3` across 191 lines. Representative macros/constants: `RZ_MTU3_TSTRA`, `RZ_MTU3_TSTRB`, `RZ_MTU3_TDDRA`, `RZ_MTU3_TDDRB`, `RZ_MTU3_TCDRA`, `RZ_MTU3_TCDRB`, `RZ_MTU3_TCBRA`, `RZ_MTU3_TCBRB`, `RZ_MTU3_TCNTSA`, `RZ_MTU3_TCNTSB`, `RZ_MTU3_TIER`, `RZ_MTU3_NFCR`, `RZ_MTU3_TSR`, `RZ_MTU3_TCR`, `RZ_MTU3_TCR2`, `RZ_MTU3_TMDR1`, and 53 more. Enums and enum-style groups: `rz_mtu3_channels`. Representative enum values: `RZ_MTU3_CHAN_0`, `RZ_MTU3_CHAN_1`, `RZ_MTU3_CHAN_2`, `RZ_MTU3_CHAN_3`, `RZ_MTU3_CHAN_4`, `RZ_MTU3_CHAN_5`, `RZ_MTU3_CHAN_6`, `RZ_MTU3_CHAN_7`, `RZ_MTU3_CHAN_8`. Defined structs: `rz_mtu3_channel`, `rz_mtu3`. Callable interfaces or inline helpers: `mutex_lock`, `mutex_unlock`, `rz_mtu3_is_enabled`, `rz_mtu3_disable`, `rz_mtu3_enable`, `rz_mtu3_8bit_ch_read`, `rz_mtu3_16bit_ch_read`, `rz_mtu3_32bit_ch_read`, `rz_mtu3_shared_reg_read`, `rz_mtu3_8bit_ch_write`, `rz_mtu3_16bit_ch_write`, `rz_mtu3_32bit_ch_write`, and 3 more.

## Control Flow
MTU3 users request a channel, gate shared access with per-channel locks, enable the parent clocked block, then perform typed 8/16/32-bit or shared-register reads and writes. Release and disable paths unwind channel ownership and active state.

## Dependencies
Direct includes are `linux/clk.h`, `linux/device.h`, `linux/mutex.h`. It references kernel-facing types such as `device`, `mutex`, `clk`.

## Integration Points
Integration points include clock providers, PWM/counter/timer child drivers, interrupt handlers, DMA setup where present, and regmap-backed register access shared by MFD cells.

## Risks
The main risk is treating these constants as generic when they are tied to specific silicon register layouts and bit meanings. Timer/ADC sequencers can race with IRQ, DMA, or child-driver ownership if enable bits and cached state are not updated atomically.

## Test and Build Signals
Build and test signals include the header compiles for every enabled consumer; enum IDs remain in sync with driver tables; register masks are used with the expected regmap width and access permissions; call sites build against helper prototypes such as `mutex_lock`, `mutex_unlock`, `rz_mtu3_is_enabled`, `rz_mtu3_disable`, `rz_mtu3_enable`, and 10 more.
