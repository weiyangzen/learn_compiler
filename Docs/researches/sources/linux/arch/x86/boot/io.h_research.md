# Research: sources/linux/arch/x86/boot/io.h

## Purpose
Abstracts early port-I/O through a tiny dispatch table so generic setup code can run unchanged on bare metal or inside a TDX guest. It undefines direct `inb`/`outb` macros and remaps them to callbacks stored in `pio_ops`.

## Important APIs/Data Structures
- `struct port_io_ops` contains function pointers for byte input, byte output, and word output.
- `init_default_io_ops` installs the raw instruction-backed helpers `__inb`, `__outb`, and `__outw`.
- Macros `inb`, `outb`, and `outw` redirect all early callers through `pio_ops`.

## Control Flow
Early boot code initializes `pio_ops` to hardware I/O instructions via `init_default_io_ops`. If `early_tdx_detect` later discovers a TDX guest, it replaces those function pointers with TDVMCALL wrappers. From that point onward every caller uses the same macro names but may be executing either raw I/O instructions or hypercalls.

## Dependencies
Depends on `asm/shared/io.h` for the raw low-level implementations and on a global `pio_ops` definition supplied by the calling boot stage.

## Integration Points
This header is the central indirection layer used by setup code, early serial, tty, and the decompressor console. It lets TDX support remain localized rather than forcing every I/O caller to branch on guest type.

## Risks
Only a minimal subset of port-I/O operations is abstracted here, so unsupported widths or read types would still require direct instructions elsewhere. A caller that uses raw `__in*` helpers instead of these macros bypasses the TDX adaptation entirely.

## Test/Build Signals
Build signal is clean substitution of the macros across setup objects. Runtime signal is that the same early console and firmware-interaction code works on both bare metal and TDX guests.
