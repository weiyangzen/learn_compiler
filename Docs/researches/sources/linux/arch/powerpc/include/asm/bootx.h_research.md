# Research: sources/linux/arch/powerpc/include/asm/bootx.h

## Purpose
Describes the BootX bootloader handoff structures used primarily on older Apple PowerPC systems. It preserves the legacy device-tree layout BootX passes to the kernel.

## Important APIs/Data Structures
Important definitions are `BOOTX_COLORTABLE_SIZE`, `struct bootx_dt_prop`, `struct bootx_dt_node`, and the entry point `bootx_init(unsigned long r4, unsigned long phys)`.

## Control Flow
There is no local runtime logic beyond the declared initializer. Consumers parse the BootX-provided device-tree blob through the legacy node/property structures and use the colormap size constant when interpreting display state.

## Dependencies
Depends on `uapi/asm/bootx.h` and on platform boot code that still supports BootX handoff conventions. The structures encode a historic format distinct from current prom/device-tree representations.

## Integration Points
Used during early boot on systems started via BootX, especially old PowerMac-style environments. It bridges bootloader-provided data into the kernel’s early architecture setup.

## Risks
Legacy boot formats are easy to bit-rot because modern systems seldom exercise them. Any mismatch between the documented layout here and the actual BootX payload will break very early boot, which is difficult to debug.

## Test/Build Signals
Build signal is successful compilation of BootX-capable early boot code. Runtime validation comes only from booting affected hardware or emulation paths that still use BootX.
