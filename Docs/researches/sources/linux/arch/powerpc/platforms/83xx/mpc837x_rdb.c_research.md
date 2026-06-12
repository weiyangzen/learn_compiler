# Research: sources/linux/arch/powerpc/platforms/83xx/mpc837x_rdb.c

## Purpose
This board file supports MPC837x RDB/WLAN systems, adding USB setup and an SD-card pinmux override on top of generic 83xx architecture initialization.

## Important APIs/Data Structures
The local helper is `mpc837x_rdb_sd_cfg()`, which rewrites SICR bits through IMMR mapping. The `board[]` array and `define_machine(mpc837x_rdb)` descriptor select multiple RDB/WLAN compatibles.

## Control Flow
Setup runs generic 83xx setup, programs USB through `mpc837x_usb_cfg()`, then maps the IMMR and reconfigures USBB/SPI-related SICR bits so those pins are used only for SD on RDB boards. Generic device publication is installed via machine initcall.

## Dependencies
Depends on shared 83xx helpers, the 837x USB configuration helper, and direct IMMR register access.

## Integration Points
Covers several compatible strings, including WLAN variants, while reusing the generic 83xx PCI/IPIC/restart/time hooks.

## Risks
The SD reconfiguration assumes the RDB board wiring differs from MDS boards and that moving USBB pins away from USB is always safe on these compatibles.

## Test/Build Signals
Build signals are the machine descriptor and USB-helper linkage. Runtime signals are successful IMMR mapping and correct SD-vs-USB mux behavior on matching boards.
