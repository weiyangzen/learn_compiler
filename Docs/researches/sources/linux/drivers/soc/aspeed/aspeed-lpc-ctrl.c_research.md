# Research: sources/linux/drivers/soc/aspeed/aspeed-lpc-ctrl.c

## Purpose
Implements a miscdevice for controlling ASPEED LPC firmware-cycle mappings and optionally mapping a reserved BMC RAM region to userspace.

## Important APIs/data structures
`struct aspeed_lpc_ctrl` stores the miscdevice, LPC syscon regmap, clock, reserved memory range, PNOR flash range, AST2600 FWH2AHB state, and SCU regmap. File operations implement `mmap` and `unlocked_ioctl`. User ABI is defined by `linux/aspeed-lpc-ctrl.h` with mapping commands such as get-size and map.

## Control flow
Probe records optional flash and reserved-memory resources, validates parent LPC compatibility, obtains the parent syscon regmap and optional AST2600 SCU regmap, enables the clock, and registers `/dev/aspeed-lpc-ctrl`. `mmap` exposes the reserved memory noncached. The map ioctl validates window type, size, alignment, and offset, programs HICR7/HICR8 address masks, optionally enables AST2600 FWH2AHB routing, and enables LPC firmware cycles in HICR5.

## Dependencies
Depends on platform/OF, reserved memory, syscon/regmap, clock framework, miscdevice, user copy helpers, and ASPEED LPC ioctl definitions.

## Integration points
The driver binds to `aspeed,ast2400-lpc-ctrl`, `aspeed,ast2500-lpc-ctrl`, and `aspeed,ast2600-lpc-ctrl` child nodes under an LPC syscon. Userspace tools configure host-visible LPC windows through the miscdevice.

## Risks
This exposes host-to-BMC mappings, so validation of size/alignment and DT memory regions is security-sensitive. The ioctl copies the mapping struct before checking command type, so unknown commands still require a valid user pointer. AST2600 FWH2AHB programming touches SCU debug control and HICR6 ordering-sensitive bits.

## Test/build signals
Build requires `CONFIG_ASPEED_LPC_CTRL`. Runtime signals include miscdevice creation, successful `GET_SIZE`, mapping a reserved memory or flash window, and host LPC access through the configured window.
