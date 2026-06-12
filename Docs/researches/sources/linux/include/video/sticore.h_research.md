# Research: sources/linux/include/video/sticore.h

## Purpose
This header defines the generic HP STI graphics firmware interface used by PA-RISC graphics console/framebuffer code. It describes STI ROM data, global configuration blocks, init/config/font/block-move call arguments, cooked font/ROM state, and direct helper APIs.

## Important APIs/Data Structures
Core structures include `region_t`, `sti_glob_cfg(_ext)`, `sti_init_*`, `sti_conf_*`, `sti_rom`, `sti_rom_font`, `sti_cooked_font`, `sti_cooked_rom`, `sti_font_*`, `sti_blkmv_*`, `sti_all_data`, and `sti_struct`. Public functions include `sti_get_rom`, `sti_font_convert_bytemode`, `sti_call`, `sti_putc`, `sti_set`, `sti_clear`, and `sti_bmove`. Macros such as `STI_PTR`, `sti_onscreen_x`, `sti_font_x`, `STI_LOWMEM`, and `REGION_OFFSET_TO_PHYS` bridge kernel memory to firmware expectations.

## Control Flow
Discovery maps and parses up to `MAX_STI_ROMS` ROMs, builds cooked ROM/font structures, initializes global configuration, then calls firmware entry points through `sti_call`. Console drawing paths call `sti_putc`, `sti_clear`, `sti_bmove`, or `sti_set`, which fill in `sti_all_data` argument blocks and invoke ROM functions. The `STI_WAIT` model implies firmware calls can return busy and require retry under locking.

## Dependencies
The header includes `<asm/io.h>` and depends on PA-RISC memory addressing, firmware ABI layout, spinlocks, PCI/device types, and low-memory allocation constraints. Comments indicate 32-bit STI ROMs on 64-bit kernels require data below 4GB.

## Integration Points
It integrates with PA-RISC console, framebuffer, PCI graphics devices, ROM probing, font rendering, and firmware-assisted block moves. `struct sti_struct` is the central object shared by sticore and clients.

## Risks
Structures mirror firmware ABI layouts with bitfields and pointer-sized fields; packing, alignment, and physical address conversion are critical. Firmware calls can have poor interrupt latency because calls may spin until the ROM stops returning busy. Incorrect low-memory allocation can break 32-bit firmware on 64-bit kernels.

## Test/Build Signals
Build signals include successful PA-RISC compilation with required asm/device types. Runtime signals include STI ROM discovery, valid screen geometry from inquiry, readable fonts, working console text output, clear and block-move operations, and no lockup during repeated firmware calls.
