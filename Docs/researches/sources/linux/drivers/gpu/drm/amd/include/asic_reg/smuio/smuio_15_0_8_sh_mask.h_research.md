# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_15_0_8_sh_mask.h

## Purpose

This header defines shift and mask constants for SMUIO 15.0.8 register fields in AMDGPU. It is a generated hardware contract: driver code can include it to pack field values into 32-bit register writes and extract field values from register reads without hard-coding bit positions.

The file covers several SMUIO address blocks: TSC/timebase registers, software timers and interrupt routing, miscellaneous topology/scratch registers, two CKSVII2C controller instances, power-management bits for the I2C controllers, ROM/SPI access controls, and GPIO/SMIO pad and interrupt controls.

## Important APIs/Data Structures

- Header guard: `_smuio_15_0_8_SH_MASK_HEADER`.
- Every field macro uses the generated pattern `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- TSC-related fields include `PWROK_REFCLK_GAP_CYCLES`, upper/lower golden TSC increment and count registers, SOC shadow registers, and `SOC_GAP_PWROK`.
- Software timer fields include `PWR_VIRT_RESET_REQ`, `PWR_DISP_TIMER_CONTROL`, `PWR_DISP_TIMER2_CONTROL`, timer debug registers, global pulse-width control, and `PWR_IH_CONTROL`.
- Miscellaneous fields include package/topology selectors in `SMUIO_MCM_CONFIG`, the full-width `IP_DISCOVERY_VERSION`, and eight full-width scratch registers.
- I2C fields are defined for both `CKSVII2C_*` and `CKSVII2C1_*` instances. They cover controller mode, target/slave addresses, data command bits, SCL high/low timing counts, interrupt status and masks, FIFO thresholds and levels, enable/status, SDA hold/setup, spike length, and component metadata.
- ROM fields include SPI/read-mode controls in `ROM_CNTL`, page mirror controls, ROM busy status, index/data/start registers, software command sizing, command/address fields, and `ROM_SW_DATA_1` through `ROM_SW_DATA_64`.
- GPIO fields include pad output/input/mask/enables, pull-up/pull-down, pinstraps, interrupt status/ack/enable/type/polarity, GPIO interrupt routing selects, SMIO index/value registers, open-drain select, and `SMIO_ENABLE`.

There are no functions, structs, or enums. The data structure is the macro namespace itself.

## Control Flow

The header has no executable control flow. Runtime code that consumes it normally follows this pattern: read or prepare a 32-bit register value, clear a field with its `_MASK`, shift the new field value by its `__SHIFT`, mask it, and write the register through the AMDGPU register access layer. For status fields, consumers read a register, apply the `_MASK`, then shift down by `__SHIFT`.

Some registers imply ordering requirements outside this file. For example, I2C configuration is typically applied while the controller is disabled, data commands are issued after target and timing setup, and interrupt status bits are cleared through the corresponding clear or acknowledge registers. ROM access similarly depends on programming index/start/command registers and polling status/done fields.

## Dependencies

This header has no direct `#include` dependencies. It depends on matching offset definitions for the same SMUIO generation so that a consumer uses the right register address with these field definitions. It also depends on AMDGPU register helper conventions that know how to combine `mm...` offset macros from companion headers with these mask/shift constants.

The masks assume 32-bit register accesses and use `L`-suffixed hexadecimal constants. Several fields intentionally expose only a subset of possible bits, such as 24-bit TSC upper halves, 25-bit ROM indices for this generation, 29-bit GPIO interrupt masks, or 31-bit GPIO pad masks.

## Integration Points

The TSC fields integrate with timebase calibration and SOC power-good sequencing. The software timer and `PWR_IH_CONTROL` fields integrate with display timer interrupts and IH credit/trigger control. `PWR_VIRT_RESET_REQ` is a virtualization-facing reset request surface with separate VF and PF bits.

The CKSVII2C field sets integrate SMUIO with board-management or sideband devices through two DesignWare-style I2C controllers. `SMUIO_PWRMGT` integrates these controllers with clock gating and reset control. ROM fields integrate with BIOS/firmware image reads over SPI/ROM mechanisms. GPIO/SMIO fields integrate pad muxing, pinstrap observation, open-drain behavior, interrupt routing, and VID-related SMIO controls.

## Risks

- This is a version-specific register contract. Using these masks with offsets from a different SMUIO generation can silently write the wrong bits.
- Several status and interrupt fields have similarly named raw, masked, clear, acknowledge, and enable registers. Confusing them can leave interrupts stuck, masked unexpectedly, or acknowledged without handling.
- Some registers have comment-only entries without masks for every possible hardware field, so consumers must not infer missing masks from nearby instances.
- The two I2C instances are nearly mirrored but use distinct field names with `1` suffixes. Mechanical reuse between instances can fail if a macro name is copied without the proper instance prefix.
- Full-width masks on scratch/data registers provide no semantic validation. Callers must know ownership and payload format externally.

## Test/Build Signals

Compilation of AMDGPU code including this header is the first signal: undefined macros or mismatched names are caught at build time. Runtime signals require hardware testing: stable TSC reads, expected power-good timing, display timer interrupts, successful VF/PF reset requests, I2C transfers including interrupt and FIFO handling, ROM reads with status polling, GPIO interrupt delivery/acknowledgement, and register dumps showing fields at the documented bit positions.
