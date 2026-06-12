# Research: sources/linux/drivers/i3c/master/ast2600-i3c-master.c

## Purpose
This platform wrapper adds ASPEED AST2600-specific setup and errata handling around the shared DesignWare I3C master implementation.

## Important APIs/Data Structures
- `struct ast2600_i3c` embeds `struct dw_i3c_master` and adds a syscon regmap, global register index, and SDA pull-up value.
- `ast2600_i3c_pullup_to_reg()` maps supported pull-up resistor values to global register fields.
- `ast2600_i3c_init()` programs AST2600 global register 0/1 before normal DesignWare bus transactions.
- `ast2600_i3c_set_dat_ibi()` adjusts DesignWare DAT entries to enable PEC for an AST2600 IBI payload erratum.
- `ast2600_i3c_ops` plugs these hooks into `dw_i3c_common_probe()`.

## Control Flow
Probe allocates wrapper state, parses `aspeed,global-regs` with one argument, converts it to a syscon regmap, reads optional `sda-pullup-ohms`, validates it, assigns AST2600 platform ops to the embedded DesignWare master, and calls the shared DesignWare probe. The DesignWare bus init later calls `ast2600_i3c_init()`. Remove retrieves the embedded DesignWare master and calls the shared remove path.

## Dependencies
- Shared `dw-i3c-master.h` interface and DesignWare implementation.
- MFD syscon/regmap for AST2600 global registers.
- OF platform properties `aspeed,global-regs` and `sda-pullup-ohms`.

## Integration Points
- Binds to `compatible = "aspeed,ast2600-i3c"`.
- Provides platform hooks consumed by `dw_i3c_master_bus_init()` and IBI DAT programming.
- Leaves runtime transfer, DAA, IBI, PM, and adapter behavior to the DesignWare core.

## Risks
- Only 2000, 750, and 545 ohm pull-up values are accepted; invalid DT logs an error but the code continues into common probe.
- The PEC workaround can truncate IBI payloads when payload-capable devices are enabled.
- Incorrect global register index can program the wrong AST2600 I3C instance.

## Test/Build Signals
- Build `CONFIG_AST2600_I3C_MASTER` with `CONFIG_DW_I3C_MASTER`.
- Probe on AST2600 DT should program global registers, then register through the DesignWare path.
- Test accepted and invalid pull-up values, IBI payload behavior, and remove/unregister flow.
