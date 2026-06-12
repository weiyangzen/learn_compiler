# Research: sources/linux/arch/arm64/kvm/vgic/vgic-debug.c

## Purpose
This file provides debugfs visibility into VGIC state. It implements seq-file iterators for the global distributor/per-vCPU IRQ state and for ITS device/ITE tables, exposing otherwise opaque in-kernel interrupt-controller state to developers and support tooling.

## Important APIs/data structures
- VGIC state iterator:
  `struct vgic_state_iter` with `nr_cpus`, `nr_spis`, `dist_id`, `vcpu_id`, `intid`.
- Main seq callbacks:
  `vgic_debug_start()`, `vgic_debug_next()`, `vgic_debug_stop()`, `vgic_debug_show()`.
- Formatting helpers:
  `print_dist_state()`, `print_header()`, `print_irq_state()`, `vgic_count_lpis()`, `iter_init()`, `iter_next()`, `end_of_vgic()`.
- Debugfs lifecycle:
  `vgic_debug_init()`, `vgic_debug_destroy()`.
- ITS-specific iterator and seq callbacks:
  `struct vgic_its_iter`,
  `vgic_its_debug_start()`, `vgic_its_debug_next()`, `vgic_its_debug_stop()`, `vgic_its_debug_show()`,
  `vgic_its_debug_init()`, `vgic_its_debug_destroy()`.

## Control flow
- VGIC state flow:
  the seq iterator first emits distributor metadata, then iterates through private IRQs per vCPU, then SPIs, and finally LPIs by switching from sequential INTID walking to xarray traversal after the regular SPI space is exhausted.
- For each IRQ row:
  `vgic_debug_show()` resolves either a per-vCPU or shared IRQ object, locks `irq_lock`, formats state flags, and drops the reference.
- ITS flow:
  `vgic_its_debug_start()` locks `its_lock`, starts at the first ITS device and ITE, advances to the requested offset, and `vgic_its_debug_show()` emits per-device headers plus event-to-IRQ/collection mapping rows.
- Debugfs creation flow:
  files `vgic-state` and `vgic-its-state@<base>` are created under the VM’s debugfs directory.

## Dependencies
- Kernel infrastructure: `linux/debugfs.h`, `linux/seq_file.h`, `linux/interrupt.h`, `linux/cpu.h`.
- KVM/VGIC internals from `linux/kvm_host.h`, `kvm/arm_vgic.h`, and local `vgic.h`.
- Uses xarray iteration for LPIs and standard list traversal for ITS device tables.

## Integration points
- Called from VGIC init/destroy paths to register or tear down debugfs files.
- Reads live VGIC distributor, IRQ, and ITS structures managed by the rest of the VGIC subsystem.
- Helpful when correlating userspace configuration, guest interrupt behavior, and internal KVM state.

## Risks
- Debugfs is diagnostic only, but it traverses live shared state and must respect locking rules. Missing or weak locking would yield inconsistent snapshots or races.
- Some views can be large for IRQ-heavy guests, especially with many LPIs or ITS mappings.
- Output format is not a stable ABI; external tooling that scrapes it can break if formatting changes.

## Test/build signals
- Build signal: depends on seq_file/debugfs and ITS/VGIC structure definitions.
- Runtime signal: presence and readability of `vgic-state` and `vgic-its-state@...` in debugfs confirm the hooks are wired.
- Diagnostic signal: counts of SPIs/LPIs and per-IRQ flags provide concrete evidence during interrupt-routing or migration debugging.
