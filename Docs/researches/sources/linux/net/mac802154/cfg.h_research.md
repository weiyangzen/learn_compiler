# Research: sources/linux/net/mac802154/cfg.h

## Purpose

`cfg.h` declares the mac802154 configuration operation table that connects the stack to cfg802154.

## Important APIs and Data Structures

- Declares `extern const struct cfg802154_ops mac802154_config_ops`.
- Uses an include guard `__CFG_H`.
- The referenced `struct cfg802154_ops` contains callbacks for interface, PHY, MAC, scan, beacon, association, disassociation, power-management, and optional LLSEC operations.

## Control Flow

The header has no executable flow. It provides the symbol declaration that lets registration code reference the callback table implemented in `cfg.c`.

## Dependencies

The header depends on `struct cfg802154_ops` being visible to translation units that include it, typically through cfg802154 headers included before or alongside this file.

## Integration Points

`cfg.c` defines `mac802154_config_ops`. mac802154 initialization/registration code can include this header to attach the operations table to a `wpan_phy`.

## Risks

Because the header does not include `<net/cfg802154.h>` itself, includers must already have the cfg802154 type definition available or compilation can fail. The symbol is a global integration point; mismatched declaration and definition would break stack registration.

## Test and Build Signals

Build signals include successful inclusion from cfg802154 registration code and prototype consistency with `cfg.c`. Runtime validation is indirect: cfg802154 operations dispatch correctly through the registered `mac802154_config_ops` table.
