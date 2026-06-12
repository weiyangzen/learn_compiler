# Research: sources/linux/arch/x86/platform/olpc/olpc_dt.c

## Purpose
This file builds an x86 device tree from OLPC Open Firmware callbacks and applies OLPC-specific fixups so later Linux drivers see the device nodes and compatibility strings they expect.

## Important APIs/Data Structures
- `prom_olpc_ops` defines an `of_pdt_ops` implementation backed by OFW calls such as `peer`, `child`, `getprop`, and `nextprop`.
- `prom_early_alloc()` provides early memory allocation for PDT construction.
- `olpc_dt_fixup()` conditionally adds compatible strings and synthetic nodes for battery, DCON, and RTC devices.
- `olpc_dt_build_devicetree()` is the exported build entry point.

## Control Flow
- The helper wrappers translate OFW client-interface words into PDT callbacks.
- Before building the tree, `olpc_dt_fixup()` inspects board revision and existing compatibility strings, then issues OFW `interpret` commands to patch older firmware trees in place.
- `olpc_dt_build_devicetree()` exits if OFW is absent, applies fixups, gets the root handle, and invokes `of_pdt_build_devicetree()`.

## Dependencies
- Depends on the OLPC OFW client interface, memblock allocation, and generic OF PDT support.
- Board-revision logic relies on OLPC revision macros and conventions.

## Integration Points
- Supplies the device-tree compatibility markers required by drivers like `olpc-xo1-rtc` and DCON/battery consumers.
- Acts as the bridge between OFW firmware data and Linux OF consumers on OLPC x86.

## Risks
- The fixup path mutates firmware state using Forth `interpret` strings; mistakes are hard to validate and firmware-version dependent.
- Early allocation and PDT construction happen before normal memory-management infrastructure is fully available.

## Test/Build Signals
- Built with `CONFIG_OLPC`.
- Runtime log reports how many bytes were used to build the PDT, giving a simple success signal.
