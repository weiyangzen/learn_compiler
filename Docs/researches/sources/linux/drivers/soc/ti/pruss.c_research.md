# Research: sources/linux/drivers/soc/ti/pruss.c

## Purpose
Implements the PRU-ICSS/ICSSG subsystem platform driver and helper APIs used by PRU remoteproc and client drivers to access PRUSS memories, configure CFG registers, and register PRUSS clock mux providers.

## Important APIs/Data Structures
Exported APIs are `pruss_get`, `pruss_put`, `pruss_request_mem_region`, `pruss_release_mem_region`, `pruss_cfg_get_gpmux`, `pruss_cfg_set_gpmux`, `pruss_cfg_gpimode`, `pruss_cfg_miirt_enable`, and `pruss_cfg_xfr_enable`. Important structures are `struct pruss`, `struct pruss_mem_region`, and local `struct pruss_private_data`.

## Control Flow
Probe sets a 32-bit coherent DMA mask, allocates `struct pruss`, maps PRUSS data memories from the `memories` child, enables runtime PM, maps the `cfg` child into both raw MMIO and regmap, registers core/IEP clock mux providers according to SoC data, and populates child platform devices. Client helpers locate PRUSS from a PRU remoteproc parent, take device references, lock memory-region ownership, and update CFG register bits through regmap.

## Dependencies
Depends on OF child nodes `memories`, `cfg`, and `clocks`, PRUSS public types from `linux/pruss_driver.h`, PRU remoteproc identification, regmap MMIO, clock provider APIs, runtime PM, and SoC-specific compatible data.

## Integration Points
PRU remoteproc drivers and Ethernet/industrial client drivers call the exported helpers for memory ownership and CFG programming. `devm_of_platform_populate` creates child PRU/RTU/TX_PRU devices below the subsystem. Clock consumers use providers created below the `cfg/clocks` node.

## Risks
Memory-region ownership relies on clients passing back the exact region pointer returned by request. Clock mux registration uses raw CFG offsets from device tree, so bad `reg` values can affect unrelated CFG bits. AM437x PRUSS0 lacks shared RAM and must be described with the matching compatible data.

## Test/Build Signals
Build with PRUSS, remoteproc, regmap, and OF platform support. Runtime signals include mapped `dram0`, `dram1`, optional `shrdram2`, successful runtime PM enable, child PRU devices populated, clock mux providers visible to consumers, and client request/release returning `-EBUSY` for overlapping memory access.
