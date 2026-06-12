# Research: sources/linux/drivers/net/dsa/microchip/ksz8.h

## Purpose
This header declares the KSZ8-family operation surface used by the Microchip KSZ common driver and bus front ends. It separates family-specific KSZ8 behavior from the common DSA registration and chip-data layers.

## Important APIs/Data Structures
- Switch lifecycle and setup: `ksz8_setup()`, `ksz8_reset_switch()`, `ksz8_switch_init()`, and `ksz8_switch_exit()`.
- Port helpers: `ksz8_get_port_addr()`, `ksz8463_get_port_addr()`, `ksz8_port_setup()`, `ksz8_cfg_port_member()`, and `ksz8_config_cpu_port()`.
- PHY helpers: `ksz8_r_phy()`, `ksz8_w_phy()`, `ksz8463_r_phy()`, and `ksz8463_w_phy()`.
- Table/stat helpers: MIB read/freeze/init, FDB/MDB add/delete/dump, VLAN filtering/add/delete, and STP address setup.
- Feature helpers: mirror add/delete, MTU change, PME indirect access, phylink link-up handling, and queue split.

## Control Flow
The header has no runtime control flow. It provides declarations so `ksz_common` and transport wrappers can call the implementation in `ksz8.c`.

## Dependencies
It includes Linux types, DSA declarations, and `ksz_common.h` for `struct ksz_device`, `struct ksz_port`, chip data, and shared callbacks.

## Integration Points
The common KSZ driver wires these functions into chip-specific operation tables. `ksz8863_smi.c` includes this header before registering KSZ8863/KSZ8873 devices through the common switch layer.

## Risks
The header exposes a broad API because KSZ8 behavior is split across common and family-specific code. Callers must choose the KSZ8463-specific address/PHY helpers only for that chip family. The declarations do not encode feature availability, so unsupported VLAN or PHY operations return errors at runtime.

## Test/Build Signals
Compilation of `ksz8.c`, `ksz_common` chip tables, and `ksz8863_smi.c` validates the declarations. Runtime validation comes from DSA setup invoking these callbacks successfully for each supported KSZ8-family chip.
