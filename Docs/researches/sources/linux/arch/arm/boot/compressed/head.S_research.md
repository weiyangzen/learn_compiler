# Research: sources/linux/arch/arm/boot/compressed/head.S

## Purpose
Implements the ARM `zImage` decompressor entry path. It normalizes the CPU mode, validates or relocates the boot data passed by firmware, optionally turns caches/MMU on long enough to run the decompressor efficiently, unpacks the compressed kernel, flushes state again, and finally branches into the decompressed kernel entry point.

## Important APIs/Data Structures
Key entry points and labels are `start`, `restart`, `wont_overwrite`, `cache_on`, `cache_off`, `cache_clean_flush`, `__enter_kernel`, and `efi_enter_kernel`. Important internal data includes the boot magic table, the `proc_types` dispatch table used to pick cache handlers by CPU ID, the local GOT/BSS relocation metadata in `LC0`/`LC1`, and the `__hyp_reentry_vectors` block used when virtualization extensions are enabled.

## Control Flow
Execution starts at `start`, saves the architecture ID and ATAG/FDT pointer, optionally drops out of HYP via `__hyp_stub_install`, computes the relocation target, and detects appended DTBs. If the target image would overlap the current decompressor, the code relocates itself upward and restarts. Once running from a safe location, it fixes up GOT entries, clears `.bss`, optionally enables caches/MMU using CPU-specific handlers, calls `decompress_kernel`, flushes the resulting image range, disables caches again, and transfers control either directly or through HYP re-entry helpers.

## Dependencies
Depends on assembler helpers from `<asm/assembler.h>`, ARM state-mode macros from `<asm/v7m.h>`, the EFI PE/COFF header fragment from `efi-header.S`, and C helpers declared in `misc.h` such as `decompress_kernel`, `atags_to_fdt`, and `fdt_check_mem_start`. Virtualization-specific flow depends on symbols provided by `hyp-stub.S`. Linker symbols from `vmlinux.lds.S` and the compressed payload in `piggy.S` are consumed heavily.

## Integration Points
This file is the handoff point between firmware/bootloader conventions and the C decompressor. It integrates appended-DTB handling, EFI stub entry, architecture-specific debug UART support, and CPU/cache policy selection. The final branch to the inflated kernel uses the architecture ID and DT/ATAG pointer restored into the standard ARM boot registers.

## Risks
The file mixes relocation, cache management, and CPU-mode transitions in position-independent assembly, so small changes can produce hard-to-debug early boot failures. The `proc_types` dispatch table must stay aligned with the actual helper layouts. Appended-DTB growth, overlap checks, and HYP/SVC transitions are all sensitive to linker layout and firmware behavior.

## Test/Build Signals
Build-time signals come from successful assembly/linking against the required linker symbols and from the `ASSERT(_edata_real == _edata, ...)` contract in the linker script. Runtime signals are boot progress strings from the decompressor, successful appended-DTB conversion, and a clean jump into the decompressed kernel without hanging in relocation or cache-management code.
