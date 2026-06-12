# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/t4_pci_id_tbl.h

## Purpose

`t4_pci_id_tbl.h` centralizes PCI device IDs for Chelsio T4, T5, and T6 adapters. It is intentionally macro-driven: including code defines the table-wrapper and entry macros, then this file expands into a driver-specific PCI ID table. This keeps one authoritative product list while allowing different drivers or functions to generate tables for PFs, PF4-style functions, VFs, or two function classes at once.

## Important APIs/Data Structures

- The required includer-provided macros are `CH_PCI_DEVICE_ID_TABLE_DEFINE_BEGIN`, `CH_PCI_DEVICE_ID_FUNCTION`, `CH_PCI_ID_TABLE_ENTRY(DeviceID)`, and `CH_PCI_DEVICE_ID_TABLE_DEFINE_END`.
- `CH_PCI_DEVICE_ID_FUNCTION2` is optional. If defined, each base device id emits two entries, one for each function selector.
- `CH_PCI_ID_TABLE_FENTRY(devid)` composes a final PCI id by ORing the base device id with `CH_PCI_DEVICE_ID_FUNCTION << 8`, and optionally with `CH_PCI_DEVICE_ID_FUNCTION2 << 8`.
- The table body lists many T4 base IDs beginning at `0x4000`, T5 base IDs beginning at `0x5000`, and T6 base IDs beginning at `0x6001`, including many custom product IDs.

## Control Flow

There is no runtime control flow. The meaningful flow is preprocessor expansion:

1. A driver defines the table wrapper and entry macros.
2. This file validates required macros with `#error`.
3. `CH_PCI_ID_TABLE_FENTRY()` is defined differently depending on whether one or two PCI function selectors are needed.
4. The table wrapper macro starts the table, every adapter id expands through `CH_PCI_ID_TABLE_FENTRY()`, and the end macro closes the table.

## Dependencies

This header depends completely on the including file to define the macro contract. It does not include Linux PCI headers itself. The comments describe the Chelsio device-id scheme `0xVFPP`, where `V` identifies adapter generation, `F` is the function class, and `PP` is the adapter product designation.

## Integration Points

The file integrates with cxgb4 or related Chelsio drivers that need a `struct pci_device_id` table or another equivalent device-id list. It is likely included after defining `CH_PCI_ID_TABLE_ENTRY()` in terms of the Linux PCI table macros and Chelsio vendor id. The same list can also support SR-IOV VF tables by choosing function number `8`.

## Risks

- Inclusion without the required macros intentionally fails compilation.
- The generated IDs depend on the function bits being ORed into bits 11:8. A wrong `CH_PCI_DEVICE_ID_FUNCTION` value can make a driver bind to the wrong PCI function class or fail to bind to supported hardware.
- The file leaves `CH_PCI_ID_TABLE_FENTRY` defined after use, so includers should avoid name collisions if they include multiple such macro tables.
- Adding product IDs in the wrong generation range or with comments that do not match hardware can create maintenance confusion and driver binding gaps.

## Test/Build Signals

Build signals are direct: missing required macros trigger `#error`, and malformed wrapper macros produce syntax errors in the generated table. Runtime validation is PCI binding behavior: supported T4/T5/T6 adapters should match the generated table for the intended PF or VF function, and unsupported function classes should not bind accidentally. A useful review check is preprocessing or inspecting the compiled PCI table for expected IDs after changing function selectors or adding device IDs.
