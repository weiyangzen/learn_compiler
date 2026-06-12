# Research: sources/linux/drivers/gpu/nova-core/nova_core.rs

## Purpose

This is the Rust module entry point for the Nova Core GPU driver. It declares the driver modules, sets up the PCI driver registration, and manages a global debugfs root for the module lifetime.

## Important APIs/Data Structures

- `MODULE_NAME` exposes the module metadata name as a `CStr`.
- `DEBUGFS_ROOT` is a process-wide optional `debugfs::Dir` used until per-module data is available.
- `DebugfsRootGuard` clears `DEBUGFS_ROOT` during module teardown.
- `NovaCoreModule` owns the pinned PCI `Registration` and the debugfs guard.
- `impl InPlaceModule for NovaCoreModule` performs module initialization.
- `module!` and `kernel::module_firmware!` declare kernel module metadata and firmware metadata generation.

## Control Flow

- Module initialization creates `debugfs::Dir::new("nova_core")` and stores it in `DEBUGFS_ROOT`.
- PCI driver registration is initialized with `Registration::new(MODULE_NAME, module)`.
- Field order ensures `_driver` is dropped before `_debugfs_guard`, so probes should be gone before the global debugfs root is cleared.
- Module metadata exposes author, description, license, and firmware information.

## Dependencies

- Kernel Rust `debugfs`, `driver::Registration`, `pci`, `InPlaceModule`, and pin-init APIs.
- Local modules: `bitfield`, `driver`, `falcon`, `fb`, `firmware`, `gfw`, `gpu`, `gsp`, `num`, `regs`, `sbuffer`, and `vbios`.
- Firmware metadata builder from `firmware::ModInfoBuilder`.

## Integration Points

- The PCI adapter connects kernel PCI discovery to `driver::NovaCore`.
- Other Nova modules can use the crate-level module declarations and the global debugfs root.
- Kernel module loading/unloading enters through the `InPlaceModule` implementation.

## Risks

- `DEBUGFS_ROOT` is mutable static state and relies on documented initialization/teardown ordering for safety.
- The TODO notes this should move to per-module data once available; current global state limits multi-instance cleanliness.
- If future code accesses `DEBUGFS_ROOT` outside the assumed init/probe/teardown windows, the unsafe invariant can break.

## Test/Build Signals

- A Rust kernel module build validates module declarations, metadata, and PCI registration types.
- Loading the module should create a `nova_core` debugfs directory.
- Unloading should unregister the PCI driver first and then remove the debugfs root without stale references.
