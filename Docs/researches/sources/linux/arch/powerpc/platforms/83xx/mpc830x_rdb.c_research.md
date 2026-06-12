# Research: sources/linux/arch/powerpc/platforms/83xx/mpc830x_rdb.c

## Purpose
This board file supports MPC830x RDB-derived systems by combining generic 83xx setup with the 831x-family USB configuration helper.

## Important APIs/Data Structures
The board compatibility array and `define_machine(mpc830x_rdb)` descriptor are the main structures. `mpc830x_rdb_setup_arch()` is the only local setup hook.

## Control Flow
Setup calls `mpc83xx_setup_arch()` and then `mpc831x_usb_cfg()`. The machine descriptor reuses shared 83xx PCI, IPIC, restart, and timebase hooks, while device publication is handled by `mpc83xx_declare_of_platform_devices()`.

## Dependencies
Depends on the shared 83xx platform layer, the 831x USB helper, and FSL PCI/IPIC infrastructure.

## Integration Points
Targets multiple compatibility strings: `MPC8308RDB`, `fsl,mpc8308rdb`, and `denx,mpc8308_p1m`.

## Risks
The board relies on the generic 831x-family USB configuration logic, which internally distinguishes among 8308/8315/831x IMMR compatibles. Any board-specific non-USB quirk would need another layer.

## Test/Build Signals
Build signals are the machine descriptor and USB-helper linkage. Runtime selection depends on the DT compatible list.
