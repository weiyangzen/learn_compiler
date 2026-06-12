# Research: sources/linux/rust/kernel/mm/virt.rs

## Purpose
This file wraps Linux `vm_area_struct` for Rust code. It models different VMA access states, distinguishing ordinary read access from initialization-time mutation and from VMAs with `VM_MIXEDMAP` set.

## Important APIs/data structures
`VmaRef` represents a VMA protected by the mmap read lock, vma read lock, or stronger synchronization. `VmaMixedMap` is a `VmaRef` with `VM_MIXEDMAP` set, enabling `vm_insert_page`. `VmaNew` represents a VMA undergoing setup in an `f_ops->mmap()` hook and allows controlled flag changes. The `flags` module re-exports VM flag constants as `vm_flags_t` values.

## Control flow
`VmaRef` exposes raw pointer, mm, flags, start, end, `zap_vma_range`, and conversion to `VmaMixedMap` when the flag is present. `VmaNew` updates flags by setting and clearing bits in `vm_flags`, then returns specialized views as needed. Permission-clearing helpers reject clearing `VM_MAYREAD`, `VM_MAYWRITE`, or `VM_MAYEXEC` if the corresponding active permission is already set.

## Dependencies
The implementation depends on `bindings::vm_area_struct`, `zap_vma_range`, `vm_insert_page`, `MmWithUser`, `Page`, `Opaque`, `to_result`, and `EINVAL`.

## Integration points
`miscdevice.rs` passes `VmaNew` into `MiscDevice::mmap`, letting misc drivers configure mappings. `mm.rs` returns `VmaRef` values from lock guards. Page mapping code uses `VmaMixedMap::vm_insert_page` after setting or checking `VM_MIXEDMAP`.

## Risks
Raw constructors are unsafe because the type only encodes lock state if the caller supplies the correct lifetime and synchronization. `zap_vma_range` silently returns on overflow or out-of-VMA ranges, currently with a TODO for warning support. Flag updates in `VmaNew` must preserve kernel-valid VMA flag combinations.

## Test/build signals
There are no local tests. Build signals include binding layout for anonymous `vm_start`, `vm_end`, and `vm_flags` fields, availability of VM flag constants, and downstream compile coverage through miscdevice mmap users.
