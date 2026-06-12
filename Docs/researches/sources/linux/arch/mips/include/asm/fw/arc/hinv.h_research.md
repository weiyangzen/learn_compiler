# Research: sources/linux/arch/mips/include/asm/fw/arc/hinv.h

## Purpose
ARCS hardware/memory inventory/configuration and system ID definitions. It acts as a firmware interface boundary used during boot, discovery, and firmware-mediated services.

## Important APIs/Data Structures
Key structs include `struct cfgdata`. Notable enums include `enum configclass`, `enum configtype`, `enum memorytype`. Important unions include `union key_u`. Typedef aliases include `CONFIGCLASS`, `CONFIGTYPE`, `IDENTIFIERFLAG`, `Class`, `MEMORYTYPE`. The macro surface is anchored by `NULL`, `SGI_ARCS_VERS`, `SGI_ARCS_REV`.

## Control Flow
There is no executable control flow in the header body. Downstream code derives behavior from macro-defined register fields, addresses, and feature selectors such as `NULL`, `SGI_ARCS_VERS`, `SGI_ARCS_REV`.

## Dependencies
Direct dependencies are `asm/sgidefs.h`, `asm/fw/arc/types.h`.

## Integration Points
Boot firmware adapters call into or decode the interfaces defined here during early machine initialization.

## Risks
Bitfield and address definitions are easy to misuse because most semantics are macro-encoded and not type-checked.

## Test/Build Signals
The header is 176 lines long, which suggests how much low-level contract surface downstream builds need to parse. Because the file is mostly declarative, useful validation comes from successful architecture builds plus runtime bring-up on the relevant platform family.
