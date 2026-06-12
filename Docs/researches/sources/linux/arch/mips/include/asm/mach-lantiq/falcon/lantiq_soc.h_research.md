# Research: sources/linux/arch/mips/include/asm/mach-lantiq/falcon/lantiq_soc.h

## Purpose
Defines platform-facing data structures and companion constants that describe board topology, firmware tables, DMA descriptors, register blocks, or platform metadata. The header is a schema contract shared by architecture code and drivers.

## Important APIs/Data Structures
Key structures: `struct pinctrl_gpio_range`.
Declared or inline entry points: `pinctrl_falcon_get_range_size()`, `pinctrl_falcon_add_gpio_range()`.
Representative macros/constants: `_LTQ_FALCON_H__`, `SOC_ID_FALCON`, `SOC_TYPE_FALCON`, `LTQ_ASC0_BASE_ADDR`, `LTQ_EARLY_ASC`, `LTQ_RST_CAUSE_WDTRST`, `LTQ_STATUS_BASE_ADDR`, `FALCON_CHIPID`, `FALCON_CHIPTYPE`, `FALCON_CHIPCONF`, `SYSCTL_SYS1`, `SYSCTL_SYSETH`.
Direct dependencies pulled in by the header: `linux/pinctrl/pinctrl.h`, `lantiq.h`.

## Control Flow
Most control flow is indirect: producer code fills the structures or programs the described registers, while consumer code reads fields, iterates arrays, or follows descriptor chains based on the published layout and flag bits.

## Dependencies
Depends on included type headers and, where present, adjacent platform headers that define nested structures or subsystem-specific field types.

## Integration Points
Integration points include early platform discovery, device registration, DMA engine setup, PCI or interrupt routing, and peripheral driver configuration that relies on exact field offsets and bit definitions.

## Risks
Layout mistakes are high impact because these headers often mirror firmware tables or memory-mapped hardware. Risks include packing mismatches, stale bit definitions, and misuse of flags that only apply to certain board revisions or SoC generations.

## Test/Build Signals
Build signal is successful compilation of code initializing or consuming the structures and macros. Runtime signals include correct board detection, device enumeration, DMA progress, and register programming on target hardware.
