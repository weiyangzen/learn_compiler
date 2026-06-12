# Research: sources/linux/drivers/mtd/nand/raw/internals.h

## Purpose
This header declares raw NAND core-internal IDs, descriptors, helper APIs, and inline wrappers. Its comment states it is for core files only and not for NAND controller drivers.

## Important APIs/Data Structures
The file defines manufacturer ID constants such as `NAND_MFR_SAMSUNG`, `NAND_MFR_MICRON`, `NAND_MFR_TOSHIBA`, and others. `struct nand_manufacturer_ops` provides vendor hooks for detection, init, cleanup, and ONFI parameter fixups. `struct nand_manufacturer_desc` maps a manufacturer ID to a name and optional ops.

It declares external flash ID tables, manufacturer ops, the `dist3_pairing_scheme`, bad-block management helpers, erase helpers, ONFI/JESD detection helpers, feature get/set helpers, raw-page not-supported callbacks, parameter-page reading, panic wait, and string sanitization.

## Control Flow
Inline helpers provide common dispatch checks. `nand_has_exec_op()` tests whether a chip has controller `exec_op`. `nand_check_op()` calls `exec_op(..., true)` when present, otherwise returns success. `nand_exec_op()` rejects missing `exec_op`, validates chip select against target count, and dispatches with `check_only=false`. `nand_controller_can_setup_interface()` checks for a setup-interface callback and rejects setup when `NAND_KEEP_TIMINGS` is set.

## Dependencies
The header depends on `<linux/mtd/rawnand.h>` for raw NAND core types, operation structures, controller ops, interface config types, and chip structures. Most declared functions are implemented by raw NAND core files outside this listed subset.

## Integration Points
This file is the internal contract used by raw NAND core implementation units. It also explains how controller `exec_op` and `setup_interface` hooks are expected to be reached from core helpers, which is relevant to the controllers in this work item that implement `exec_op` or attach callbacks.

## Risks
Controller drivers are explicitly warned not to include this header, so moving declarations from public headers into this file can break out-of-tree or incorrectly layered drivers. `nand_check_op()` returns success when no `exec_op` exists, preserving legacy behavior but making "can this exact op run" less strict for legacy controllers. `nand_exec_op()` warns and returns `-EINVAL` if the requested CS is outside the target count.

## Test/Build Signals
Compile raw NAND core users that include this header and verify manufacturer ops, ONFI/JESD detection, BBT helpers, and `exec_op` dispatch resolve. Unit-level validation should exercise the inline checks with missing controller ops, valid controller ops, `NAND_KEEP_TIMINGS`, and invalid chip-select values.
