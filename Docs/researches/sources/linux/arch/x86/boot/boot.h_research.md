# Research: sources/linux/arch/x86/boot/boot.h

## Purpose
This is the central header for x86 real-mode setup code. It defines the boot-time helper API surface for segment access, heap allocation, BIOS register framing, command-line scanning, console I/O, and cross-file function prototypes used by the early boot code.

## Important APIs/Data Structures
- Global boot state: `extern struct setup_header hdr;` and `extern struct boot_params boot_params;`.
- Segment helpers: `set_fs()`, `set_gs()`, `rdfs{8,16,32}()`, `wrfs{8,16,32}()`, `rdgs{8,16,32}()`, `wrgs{8,16,32}()`, `memcmp_fs()`, and `memcmp_gs()`.
- Heap helpers: `RESET_HEAP()`, `GET_HEAP()`, and `heap_free()`.
- BIOS call ABI: `struct biosregs` plus `intcall()`.
- Inline command-line frontends: `cmdline_find_option()` and `cmdline_find_option_bool()`.
- Function prototypes cover the rest of setup code such as `enable_a20()`, `query_apm_bios()`, `validate_cpu()`, `detect_memory()`, and `go_to_protected_mode()`.

## Control Flow
- The header first sets constants and includes the minimal boot environment headers.
- It then defines inline CPU/segment/I/O helpers used directly in performance- and size-sensitive boot code.
- Mid-file, it declares heap state and allocation helpers for dynamic setup-time data.
- The latter half documents the callable API between individual real-mode source files through prototypes and inline wrappers.

## Dependencies
- Depends on Linux types, boot parameter definitions, EDD structures, asm helpers, and local headers like `bitops.h`, `ctype.h`, `cpuflags.h`, and `io.h`.
- Many helpers assume the segmented real-mode memory model and `absolute_pointer()` behavior supplied by asm headers.

## Integration Points
- Nearly every file in `arch/x86/boot/` includes this header.
- `bioscall.S` must remain structurally aligned with `struct biosregs` defined here.
- The command-line parser file implements the underlying `__cmdline_find_option*()` functions that this header wraps.

## Risks
- This header is effectively a boot ABI. Changing inline helpers, heap semantics, or `biosregs` layout can break multiple assembly and C files at once.
- Segment-based accessors are subtle and tightly bound to real-mode execution assumptions.
- The header centralizes declarations for many boot files, so stale prototypes are a real maintenance hazard.

## Test/Build Signals
- Successful compilation of the setup directory is a strong build signal because most objects depend on this header.
- Runtime signals include correct BIOS-call behavior, command-line parsing, and memory/console helpers during the setup phase.
