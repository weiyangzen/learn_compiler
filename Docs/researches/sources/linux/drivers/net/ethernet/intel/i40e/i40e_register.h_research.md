# Research: sources/linux/drivers/net/ethernet/intel/i40e/i40e_register.h

## Purpose

`i40e_register.h` defines the i40e hardware register map and bitfield masks used by the driver. It is a macro-only hardware contract: register offsets, indexed register address formulas, shifts, masks, reset domains, and maximum indices are encoded here for Admin Queue, resets, GPIO/MDIO, interrupts, queues, DCB, NVM, filtering, statistics, PTP/timesync, malicious-driver detection, virtualization, and other PF/global hardware blocks.

The file gives implementation code symbolic names for direct MMIO access through helpers such as `rd32()` and `wr32()`.

## Important APIs/Data Structures

The primary macro is `I40E_MASK(mask, shift)`, which forms a 32-bit shifted mask. Most register fields follow a consistent pattern:

- `*_SHIFT` gives the bit offset.
- `*_MASK` gives the shifted mask.
- Indexed register macros such as `I40E_QRX_ENA(_Q)` or `I40E_PRTTSYN_RXTIME_L(_i)` compute offsets from a base plus stride.
- `*_MAX_INDEX` documents upper bounds for indexed register ranges.

Important register groups include:

- Admin Queue PF registers: `I40E_PF_ATQ*`, `I40E_PF_ARQ*`, and queue length enable/overflow/critical bits.
- DCB and flow-control registers: `I40E_PRTDCB_*`, including traffic class, PFC, ETS, and flow-control status/configuration fields.
- Firmware/reset/global status: `I40E_GL_FWSTS*`, `I40E_GLGEN_RSTAT`, `I40E_GLGEN_RSTCTL`, `I40E_GLGEN_RTRIG`, and `I40E_GLGEN_STAT`.
- GPIO/MDIO support: `I40E_GLGEN_GPIO_CTL()`, `I40E_GLGEN_GPIO_SET`, `I40E_GLGEN_MSCA()`, and `I40E_GLGEN_MSRWD()`.
- Interrupt control: `I40E_PFINT_*`, `I40E_GLINT_CTL`, interrupt cause, enable, dynamic control, ITR, linked-list, and rate registers.
- Queue control: `I40E_QRX_ENA()`, `I40E_QRX_TAIL()`, `I40E_QTX_CTL()`, `I40E_QTX_ENA()`, `I40E_QTX_HEAD()`, and `I40E_QTX_TAIL()`.
- NVM registers: `I40E_GLNVM_FLA`, `I40E_GLNVM_GENS`, `I40E_GLNVM_SRCTL`, `I40E_GLNVM_SRDATA`, and `I40E_GLNVM_ULD`.
- Filtering/RSS/Flow Director: `I40E_GLQF_*`, `I40E_PFQF_*`, hash key/LUT, filter count/status, and flexible parsing fields.
- Statistics: `I40E_GLSW_*` and `I40E_GLV_*` counters for switch/VSI traffic.
- PTP/timesync: `I40E_PRTTSYN_CTL0`, `I40E_PRTTSYN_CTL1`, increment/time/timestamp/event/aux/target/clock-output/adjust registers.
- Malicious-driver and virtualization detection/control: `I40E_GL_MDET_*`, `I40E_PF_MDET_*`, `I40E_VP_MDET_*`, and `I40E_PF_VT_PFALLOC`.

## Control Flow

This header has no runtime control flow. Its macros are expanded by implementation code when reading or writing MMIO registers. Control-flow implications come from the hardware semantics encoded in the names: for example, PTP code reads low timestamp registers before high registers, NVM code polls the SRCTL done bit, and interrupt code toggles enable masks using the definitions here.

The file uses a normal include guard and then emits definitions in groups. Some macros are repeated near the end for compatibility or late additions, such as another `I40E_GLNVM_FLA` definition matching the earlier one.

## Dependencies

The macros use `u32`, so including code must have Linux integer types available before or through surrounding headers. The register definitions are consumed by i40e implementation files that perform MMIO access, including the listed NVM and PTP source files.

The file itself does not include other headers. It assumes the broader driver include stack supplies required base types and MMIO helper declarations.

## Integration Points

Direct users include any code that calls `rd32()` or `wr32()` with i40e register offsets. In the listed subset:

- `i40e_nvm.c` uses `I40E_GLNVM_GENS`, `I40E_GLNVM_FLA`, `I40E_GLNVM_SRCTL`, `I40E_GLNVM_SRDATA`, and `I40E_GLVFGEN_TIMER`-related timing constants from the surrounding register/type set.
- `i40e_ptp.c` uses the `I40E_PRTTSYN_*`, `I40E_PFINT_ICR0_ENA`, and `I40E_GLGEN_GPIO_*` groups to configure PHC time, timestamp interrupts, external events, GPIO pins, and LEDs.

The definitions are also part of the implicit hardware ABI between the driver and Intel Ethernet controller register layout. Any wrong value affects hardware behavior directly.

## Risks

- Register offsets and masks are hardware-specific. A typo can cause reads/writes to the wrong MMIO location or wrong bitfield, with potentially severe device behavior.
- Indexed register macros do not enforce bounds at compile time. Callers must respect documented `_i`, `_Q`, `_VF`, or `_INTPF` ranges and `*_MAX_INDEX` constants.
- `I40E_MASK()` shifts a `u32`; masks requiring values beyond 32 bits would be inappropriate here.
- Duplicate definitions must remain identical. Divergent duplicates would create preprocessor warnings or hard-to-debug build issues.
- Reset-domain comments are informational and not enforced. Code must still know whether a field survives PF, core, global, EMP, PCI, or power-on reset.

## Test/Build Signals

Build signals are mostly preprocessor and compile checks: missing macros break source files, duplicate incompatible definitions produce warnings/errors, and type availability for `u32` must be satisfied by include order.

Runtime validation requires hardware-level tests: Admin Queue initialization, NVM Shadow RAM reads, PTP clock setup, interrupt delivery, queue enable/disable, GPIO pin programming, and statistics reads all indirectly validate these definitions. There are no standalone tests for this header; errors are usually detected by driver malfunction, register readback mismatches, firmware errors, or hardware feature failures.
