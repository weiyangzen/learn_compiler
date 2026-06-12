# Research: sources/linux/rust/kernel/pci/id.rs

## Purpose

This file defines typed PCI class-code and vendor-ID wrappers for Rust PCI drivers. It makes common constants available as named Rust associated constants and provides formatting suitable for driver logs and ID-table construction.

## Important APIs/Data Structures

`Class(u32)` represents a 24-bit PCI class code. `ClassMask` represents supported matching masks: full 24-bit class matching or base/subclass matching. `Vendor(u16)` represents a PCI vendor ID. The `define_all_pci_classes!` and `define_all_pci_vendors!` macros generate many associated constants from kernel binding constants and implement `Display` by name with a hex fallback.

`Class::from_raw` is crate-private to trusted PCI device wrappers, while `Class::as_raw` is public for table construction. `Class::to_24bit_class` normalizes 16-bit class constants by shifting them to the upper 16 bits of the 24-bit class format. `Vendor::from_raw` is crate-private, and `Vendor::as_raw` is public.

## Control Flow

There is no runtime bus control flow. Values are constructed from raw fields read by `pci.rs` or from generated associated constants. Formatting matches the current value against generated constants and prints the symbolic name when available; otherwise debug formatting emits fixed-width hex. `ClassMask::try_from` accepts only the two supported raw masks and rejects others with `EINVAL`.

## Dependencies

The file depends on `bindings` PCI class/vendor constants, `fmt`, `Error`, `EINVAL`, and `Result`. It has no direct C calls.

## Integration Points

`pci.rs` re-exports `Class`, `ClassMask`, and `Vendor`. `DeviceId::from_id` consumes `Vendor`; `DeviceId::from_class_and_vendor` consumes `Class`, `ClassMask`, and `Vendor`; `Device::pci_class` returns `Class`; `Device::vendor_id` returns `Vendor`. The formatting impls support `dev_info!` style diagnostics.

## Risks

The generated constant lists must stay synchronized with the binding constants. `to_24bit_class` assumes any constant greater than `0xffff` is already in 24-bit form and any smaller value should be shifted; unusual future constants could violate that assumption. `Vendor::from_raw` and `Class::from_raw` do not validate against known constants, so unknown hardware IDs are accepted and printed as hex.

## Test/Build Signals

Build coverage comes from resolving every referenced binding constant. Rustdoc examples exercise class logging. `ClassMask::try_from` has explicit `EINVAL` behavior for unsupported masks. No local tests are defined.
