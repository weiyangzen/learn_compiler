# Research: sources/linux/arch/mips/lantiq/xway/dcdc.c

## Purpose
- Registers a minimal DT-driven platform driver that maps the XRX200 DCDC block and logs the measured core voltage.

## Important APIs/Data Structures
- `dcdc_probe()` is the only operational function, backed by the `dcdc_match[]` OF table and `dcdc_driver` registration.
- `dcdc_membase` plus `dcdc_r8()`/`dcdc_w8()` macros define access to the regulator registers.

## Control Flow
- At `arch_initcall` time the platform driver is registered.
- Probe remaps the first device resource, reads `DCDC_BIAS_VREG1`, scales the byte value by 8 mV, and emits an informational log line.

## Dependencies
- Depends on a device-tree node compatible with `lantiq,dcdc-xrx200` and on generic platform-driver probing.
- Uses only Lantiq MMIO helpers; it does not integrate with the kernel regulator framework.

## Integration Points
- This is primarily an informational bring-up hook rather than a full voltage-control driver.
- It relies on the XWAY platform code having already enabled the underlying bus/clock resources needed for MMIO access.

## Risks
- Because it does not manage the regulator, its main risk is false confidence: it only reports a register-derived voltage and cannot enforce or validate policy changes.

## Test/Build Signals
- The expected runtime signal is `Core Voltage : <n> mV` in the log.
- Driver-registration failure is also logged, but there are no dedicated tests.
