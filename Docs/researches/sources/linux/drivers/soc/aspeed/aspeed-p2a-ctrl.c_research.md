# Research: sources/linux/drivers/soc/aspeed/aspeed-p2a-ctrl.c

## Purpose
Implements a miscdevice for controlling the ASPEED P2A bridge, which exposes BMC memory regions to the host through VGA MMIO/P2A paths.

## Important APIs/data structures
`struct aspeed_p2a_ctrl` stores the miscdevice, SCU regmap, model region table, reference tracking, and optional reserved-memory range. `struct aspeed_p2a_user` tracks per-open read and read-write references. Model data defines six address regions and SCU2C bits for AST2400/AST2500.

## Control flow
Probe obtains optional reserved memory, gets parent syscon regmap, selects model data, disables all regions/bridge, and registers `/dev/aspeed-p2a-ctrl`. Open allocates per-file tracking. The set-window ioctl increments read or read-write references, enables matching regions for write access by clearing SCU2C bits, and enables the P2A bridge. Release decrements all references, disables regions with no remaining writers, and disables the bridge when no readers/writers remain. `mmap` exposes the reserved region noncached.

## Dependencies
Depends on platform/OF, reserved memory, syscon/regmap, miscdevice, mmap helpers, mutexes, and `linux/aspeed-p2a-ctrl.h` ioctl definitions.

## Integration points
Binds to `aspeed,ast2400-p2a-ctrl` and `aspeed,ast2500-p2a-ctrl` child nodes. Userspace controls host-visible read/read-write windows and can map the backing reserved memory.

## Risks
This is a high-risk host/BMC memory exposure surface. Reference accounting must remain balanced across ioctl/open/release. Address range matching can enable multiple coarse hardware regions for one requested span. Remove only deregisters the miscdevice and does not explicitly disable all bridge regions.

## Test/build signals
Build requires `CONFIG_ASPEED_P2A_CTRL`. Runtime tests include set-window read-only/read-write paths, multiple simultaneous opens, release cleanup, bridge disable after last close, mmap bounds checks, and host access tests.
