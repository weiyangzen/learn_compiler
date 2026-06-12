# Research: sources/linux/drivers/scsi/lpfc/lpfc_compat.h

## Purpose

`lpfc_compat.h` provides small compatibility helpers for copying data to and from LPFC SLIM I/O memory. The key issue is endian behavior: adapter SLI memory contains little-endian long words, so big-endian hosts must perform 32-bit `writel()`/`readl()` accesses instead of byte-oriented I/O copies.

## Important APIs and Data Structures

- `lpfc_memcpy_to_slim(void __iomem *dest, void *src, unsigned int bytes)` copies host memory to adapter SLIM memory.
- `lpfc_memcpy_from_slim(void *dest, void __iomem *src, unsigned int bytes)` copies adapter SLIM memory to host memory.
- Under `__BIG_ENDIAN`, both helpers cast to `uint32_t` pointers and transfer `bytes / 4` words with explicit MMIO accessors.
- Under little-endian builds, `lpfc_memcpy_to_slim()` uses `__iowrite32_copy()` and `lpfc_memcpy_from_slim()` uses `memcpy_fromio()`.

## Control Flow

The file is entirely inline and compile-time selected:

- If `__BIG_ENDIAN` is defined, the `to_slim` helper loops over 32-bit words, calls `writel()` for each word, and immediately reads back from the destination to flush posted writes. The `from_slim` helper loops over 32-bit words and assigns each `readl()` result to host memory.
- Otherwise, the `to_slim` helper converts byte count to 32-bit word count for `__iowrite32_copy()`, and `from_slim` delegates to `memcpy_fromio()`.

## Dependencies

The header includes `<asm/byteorder.h>` for endian selection and relies on Linux MMIO helpers: `writel()`, `readl()`, `__iowrite32_copy()`, and `memcpy_fromio()`. The functions operate on `void __iomem *` adapter memory and normal host buffers.

## Integration Points

These helpers are intended for driver code that must access SLI memory consistently across host architectures. They isolate endian-specific behavior behind the same two inline function names, allowing higher-level LPFC code to copy mailbox or control data without duplicating endian checks.

## Risks

- Both big-endian helpers copy only `bytes / 4` full words. Callers must pass lengths that are multiples of four or trailing bytes are ignored.
- The source and destination are cast to `uint32_t` pointers; misaligned buffers would be unsafe on architectures that require alignment.
- The little-endian `from_slim` path copies bytes, while the big-endian path copies words. Callers depending on byte-granular odd sizes would behave differently.
- The write-flush readback in the big-endian `to_slim` path is important for ordering; removing it could expose posted-write timing problems.

## Test and Build Signals

- Build coverage must include both endian branches to catch missing MMIO helper declarations or type issues.
- Runtime tests on big-endian or emulated big-endian configurations should verify 32-bit word ordering when writing and reading SLIM memory.
- Static checks should confirm callers pass word-aligned buffers and byte counts divisible by `sizeof(uint32_t)`.
