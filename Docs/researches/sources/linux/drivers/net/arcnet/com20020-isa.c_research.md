# Research: sources/linux/drivers/net/arcnet/com20020-isa.c

## Purpose
This driver supports ISA ARCnet cards using the COM20020 chipset. It allocates an ARCnet netdevice, validates a configured I/O base, optionally probes IRQ, and delegates common COM20020 setup to shared COM20020 code.

## Important APIs/Data Structures
- `com20020isa_probe()` reserves I/O ports, checks hardware presence, auto-probes IRQ when absent, and calls `com20020_found()`.
- Module parameters configure `node`, `io`, `irq`, `device`, `timeout`, `backplane`, `clockp`, and `clockm`.
- `com20020_init()` allocates/configures the ARCnet device and private COM20020 settings.
- `com20020_exit()` unregisters and releases device resources.

## Control Flow
Module init allocates an ARCnet device, applies station ID and COM20020 private settings, sets base I/O/IRQ, normalizes IRQ 2 to 9, and probes. Probe requires a nonzero I/O base, reserves the COM20020 I/O region, rejects empty status reads, runs `com20020_check()`, optionally generates interrupts to identify IRQ, then calls `com20020_found()`. Built-in boot setup parses `com20020=` arguments into the same parameters.

## Dependencies
The file depends on ARCnet core allocation helpers, shared COM20020 declarations, I/O port APIs, legacy IRQ probing, module parameters, and netdevice registration.

## Integration Points
`dev->netdev_ops` is set to `com20020_netdev_ops`, while common COM20020 code supplies hardware behavior after `com20020_found()`. The ARCnet core later uses the installed callbacks for open, TX/RX, and interrupts.

## Risks
There is no full I/O autoprobe; an incorrect `io` parameter fails or can conflict with another device. Legacy IRQ probing is timing-sensitive and unavailable on some modern systems. Cleanup depends on only releasing resources that were successfully acquired by probe/common setup.

## Test/Build Signals
Build is controlled by `CONFIG_ARCNET_COM20020_ISA`. Runtime signals include I/O reservation failures, empty-address detection, IRQ autoprobe failure messages, and successful netdevice registration through common COM20020 code.
