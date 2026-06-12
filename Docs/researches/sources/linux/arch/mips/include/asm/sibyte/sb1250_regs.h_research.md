# Research: sources/linux/arch/mips/include/asm/sibyte/sb1250_regs.h

## Purpose
This header is the master SB1250 register-address map. It defines physical base addresses, per-block relative offsets, instance-spacing helpers, and broad physical address-window constants for the SoC’s internal peripherals and externally visible memory-mapped regions.

## Important APIs/Data Structures
Key exported address families include:
- Memory-controller bases and register offsets.
- L2 cache control/test addresses.
- PCI/HT header windows.
- Ethernet MAC and DMA bases, channel-spacing helpers, and MAC-local register offsets.
- DUART base/register helpers.
- Additional sections later in the file for generic bus, GPIO, SMBus, system control/debug, synchronous serial, data mover, CRC/CTCP helper registers, and physical address-map constants.

Representative helper macros are `A_MC_REGISTER(ctlid, reg)`, `A_MAC_REGISTER(macnum, reg)`, `A_MAC_DMA_REGISTER(macnum, txrx, chan, reg)`, and `A_DUART_CHANREG(chan, reg)`.

## Control Flow
The file’s control flow is primarily compile-time:
1. Feature-gate blocks that only exist on 1250/112x parts.
2. Expose shared blocks unconditionally where appropriate.
3. Use base-plus-offset composition macros so consumers can calculate the address of a specific instance/register pair.

At runtime, consumers choose a subsystem instance, derive an address with these macros, and then apply the corresponding field-definition header to populate the register contents.

## Dependencies
The direct dependency is `asm/sibyte/sb1250_defs.h`, which provides feature predicates and integer helpers used in the physical address map.

## Integration Points
This header is the address-side partner for every block-specific header in this work item:
- `sb1250_mc.h`
- `sb1250_l2c.h`
- `sb1250_dma.h`
- `sb1250_mac.h`
- `sb1250_genbus.h`
- `sb1250_ldt.h`

It is also the base register layer inherited by `bcm1480_regs.h`.

## Risks
- The file is broad and mixes absolute addresses, relative offsets, and instance arithmetic; using the wrong category can generate a valid-looking but wrong address.
- Several comments acknowledge compatibility compromises, including symbols retained because other macros depend on them.
- `MAC_NUM_PORTS` is explicitly called out as not universally correct, which is a warning sign for consumers that treat it as authoritative.
- Feature-gated block visibility means code that assumes a block always exists can fail at compile time or, worse, use the wrong fallback path.

## Test/Build Signals
Strong signals include:
- Successful compilation of drivers and platform code that consume each major block family.
- Separate build coverage for `SIBYTE_HDR_FEATURE_1250_112x`, later 1250 passes, and BCM1480-compatible shared pieces.
- Low-level bring-up logs or tests showing that derived addresses for MC, MAC, DMA, DUART, and system-control blocks match expected hardware locations.
