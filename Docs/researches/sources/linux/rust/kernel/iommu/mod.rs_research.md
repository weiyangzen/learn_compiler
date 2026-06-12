# Research: sources/linux/rust/kernel/iommu/mod.rs

## Purpose
This file is the top-level namespace for Rust IOMMU support.

## Important APIs and Data Structures
- `pub mod pgtable` exposes IOMMU page-table management wrappers.

## Control Flow
There is no runtime control flow. The file only declares the page-table submodule.

## Dependencies
It depends on sibling `iommu/pgtable.rs`.

## Integration Points
Drivers import `kernel::iommu::pgtable` through this module when they need low-level io-pgtable allocation and mapping.

## Risks
As an organizational module, the main risk is namespace/API visibility change affecting users of `kernel::iommu::pgtable`.

## Test/Build Signals
Build signal is successful submodule inclusion.
