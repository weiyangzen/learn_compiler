# Research: sources/linux/drivers/net/ethernet/brocade/bna/bfa_defs_mfg_comm.h

## Purpose
`bfa_defs_mfg_comm.h` defines shared manufacturing and VPD constants for Brocade/QLogic adapters. It classifies card types, encodes GPIO-derived adapter properties, identifies mezzanine cards, and describes flash VPD layout.

## Important APIs/data structures
- Manufacturing version constants identify current, uninitialized, encrypted, and version-1 layout values.
- Card-type enum values cover Crossbow, FC, CNA10, mezzanine, Prowler, Chinook, and invalid adapters.
- `bfa_mfg_is_mezz(type)` classifies mezzanine card types.
- GPIO constants describe legacy card-detection encodings and prototype bit.
- `bfa_mfg_adapter_prop_init_gpio(gpio, card_type, prop)` maps GPIO values to adapter property bits, port count, supported speed, and card type.
- VPD constants and `struct bfa_mfg_vpd` describe a packed VPD block with signature, checksum, vendor, length, and data bytes.

## Control flow
Most content is declarative, with the GPIO macro acting as inline decision logic. The macro strips prototype state, switches on the remaining GPIO code, sets adapter properties, and assigns a manufacturing card type or unsupported/invalid state.

## Dependencies
The file includes `bfa_defs.h` and uses property macros such as `BFI_ADAPTER_SETP`, `BFI_ADAPTER_PROTO`, `BFI_ADAPTER_TTV`, and `BFI_ADAPTER_UNSUPP` from lower-level firmware interface headers included through the broader BFA definitions.

## Integration points
Manufacturing parsing and IOC attribute construction use these constants to turn flash/GPIO data into driver-visible card identity, port count, speed, capabilities, and VPD vendor information.

## Risks
The `bfa_mfg_adapter_prop_init_gpio` macro mutates its `gpio`, `card_type`, and `prop` arguments, so callers must avoid arguments with side effects. Missing `break` after `CB_GPIO_TTV` intentionally falls through to two-port FC8 handling; changing it would alter behavior. The header participates in a guarded include cycle with `bfa_defs.h`, so new declarations should be placed carefully.

## Test/build signals
Build signals are successful compilation of manufacturing and IOC code. Runtime signals include correct card-type identification from GPIO/manufacturing blocks, proper prototype/TTV flags, valid mezzanine detection, and VPD data parsing with expected vendor/length values.
