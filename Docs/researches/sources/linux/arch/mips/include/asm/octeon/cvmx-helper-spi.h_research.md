# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-helper-spi.h

## Purpose
Declares helper-layer support for SPI-based packet interfaces on Octeon, covering discovery, enablement, and link-state management.

## Important APIs/Data Structures
- `__cvmx_helper_spi_probe(int interface)` determines whether a SPI interface is present and how many ports it contributes.
- `__cvmx_helper_spi_enumerate(int interface)` provides explicit port enumeration.
- `__cvmx_helper_spi_enable(int interface)` performs the bring-up once the common packet path is staged.
- `__cvmx_helper_spi_link_get` and `__cvmx_helper_spi_link_set` use `union cvmx_helper_link_info` as the normalized link contract.

## Control Flow
The header follows the same helper lifecycle as the other media-specific headers: probe while the interface is down, enumerate ports, enable with IPD already on and PKO still off, then keep steady-state link information synchronized through get/set operations. This gives SPI interfaces the same external control shape as Ethernet-like helpers even though the medium is different.

## Dependencies
- Depends on the generic link-state union from `cvmx-helper.h`.
- Depends on an implementation that understands SPI packet-interface registers and any associated GMX programming.
- Assumes the generic helper framework manages the global ordering around IPD and PKO.

## Integration Points
- Included through the top-level helper header and selected by interface-mode dispatch.
- Used by packet-I/O initialization code that wants one common bring-up state machine across media types.

## Risks
- Normalizing SPI state into the same `link_info` structure used by Ethernet-style interfaces is convenient, but it can hide SPI-specific constraints or status semantics.
- A wrong enable order can leave the interface partially alive in hardware while higher-level code assumes it is functional.

## Test/Build Signals
- Prototype usage is the main build signal.
- Practical runtime signals are successful interface discovery, stable port enumeration, and correct data-path activation once the SPI interface is enabled.
