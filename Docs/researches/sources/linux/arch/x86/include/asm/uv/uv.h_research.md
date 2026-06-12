# Research: sources/linux/arch/x86/include/asm/uv/uv.h

## Purpose
Provides the top-level UV platform detection and initialization interface for x86 kernels, along with a compact UV type-mask helper.

## Important APIs/Data Structures
The file defines `enum uv_system_type { UV_NONE, UV_LEGACY_APIC, UV_X2APIC }`, the helper `uv(int uvtype)` for building hub-type masks, and the public platform hooks `get_uv_system_type()`, `is_early_uv_system()`, `is_uv_system()`, `is_uv_hubbed()`, `uv_cpu_init()`, `uv_nmi_init()`, and `uv_system_init()`. It also exports `uv_systab_phys` when `CONFIG_X86_UV` is enabled.

## Control Flow
Early boot code can call `is_early_uv_system()` before full UV initialization by checking whether `uv_systab_phys` points to a valid EFI table. Full UV-enabled kernels then progress through CPU, NMI, and system initialization via the declared hooks; non-UV builds compile to stubs returning `UV_NONE` or zero.

## Dependencies
Under `CONFIG_X86_UV`, the header depends on `linux/efi.h`. Outside that config it is a stub-only compatibility layer.

## Integration Points
This file is the front door for generic x86 platform code deciding whether to activate UV-specific paths. More detailed hub, BIOS, and IRQ logic in the UV subdirectory depends on the detection and initialization contract declared here.

## Risks
Because many higher-level decisions branch on these helpers, false positives or negatives in early UV detection would mis-route platform setup. The `uv()` mask helper also assumes a bounded UV type namespace; callers using arbitrary values just get a permissive fallback mask of `1`.

## Test/Build Signals
`CONFIG_X86_UV` is the main build signal. Runtime validation comes from correct early detection via `uv_systab_phys` and successful progression into UV-specific init paths only on actual UV systems.
