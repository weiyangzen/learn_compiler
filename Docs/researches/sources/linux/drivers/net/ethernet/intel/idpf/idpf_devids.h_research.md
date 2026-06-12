# Research: sources/linux/drivers/net/ethernet/intel/idpf/idpf_devids.h

## Purpose

This header centralizes PCI device IDs for IDPF PF and VF devices.

## Important APIs/Data Structures

- `IDPF_DEV_ID_PF` is defined as `0x1452`.
- `IDPF_DEV_ID_VF` is defined as `0x145C`.

## Control Flow

There is no executable control flow. The constants are intended for PCI ID tables and device matching code elsewhere in the driver.

## Dependencies

The header has no includes beyond its include guard and uses only preprocessor constants.

## Integration Points

IDPF probe or PCI table code can include this header to match PF and VF device IDs without duplicating numeric literals.

## Risks

Incorrect device IDs prevent probe from binding to supported hardware or could bind the driver to the wrong device. Because this file has only constants, updates must be coordinated with PCI ID tables and documentation.

## Test/Build Signals

Compile checks are minimal. Runtime validation is PCI probe matching for PF ID `0x1452` and VF ID `0x145C`.
