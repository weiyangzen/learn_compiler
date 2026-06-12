# Research: sources/linux/arch/mips/include/asm/octeon/octeon.h

## Purpose
`octeon.h` is the higher-level platform contract for Octeon MIPS systems. It exposes boot-memory allocators, board/runtime query helpers, boot-descriptor layout, NPI accessors, IRQ integration hooks, and a detailed CPU memory-control register layout.

## Important APIs/data structures
- Boot memory APIs: `octeon_bootmem_alloc*()`, `octeon_bootmem_free_named()`, `octeon_bootmem_lock()`, and `unlock()`.
- Platform query helpers: `octeon_is_simulation()`, `octeon_is_pci_host()`, `octeon_usb_is_ref_clk()`, clock-rate getters, board type/boot-argument helpers, and `octeon_user_io_init()`.
- `struct octeon_boot_descriptor` is the bootloader-to-software handoff structure with stack/heap addresses, args, flags, core mask, clocks, board/chip identity, and descriptor pointers.
- `union octeon_cvmemctl` gives a detailed typed view of the CPU memory-control register, including CVMSEG enablement, write-buffer policy, timeout tuning, XKPHYS access controls, and BIST bits.
- Inline MMIO accessors `octeon_npi_write32()` and `octeon_npi_read32()` abstract the NPI byte-lane quirk (`address ^ 4`).
- IRQ/DT integration hooks and multiplier save/restore entry points are declared for other subsystems.

## Control flow
- There is little executable logic in this header; the notable inline flow is NPI access, which writes/reads 32-bit values via 64-bit MMIO helpers and forces a readback after writes.
- SMP setup collapses to a no-op inline when `CONFIG_SMP` is disabled.
- Most other behavior is delegated to external platform implementations.

## Dependencies
- Includes `cvmx.h` and `asm/bitfield.h`.
- Depends on Linux IRQ, DT, semaphore, and PCI/platform infrastructure through forward declarations and external functions.

## Integration points
- Central to board bring-up, early boot memory allocation, DT pruning, IRQ wiring, and low-level device initialization on Octeon systems.
- Bridges bootloader data into the wider Octeon runtime through `octeon_bootinfo`, boot descriptor structures, and clock/board helpers.

## Risks
- The boot descriptor layout is partially consumed by assembly and must not drift.
- Memory-control and NPI register access are highly hardware-specific; incorrect use can destabilize the platform.
- Many declarations are cross-subsystem hooks, so ABI mismatches are likely to fail late at link or runtime rather than within this header.

## Test/build signals
- This header contributes mostly platform ABI declarations and a few inlines.
- Practical validation would come from Octeon boot, IRQ, PCI, and DT code paths; I did not run them in this task.
