# Research: sources/linux/drivers/misc/genwqe/card_dev.c

## Purpose
Implements the GenWQE user-facing character device. It provides open/close tracking, mmap-backed coherent DMA buffers, memory pin/unpin ioctls, register access, flash update/read operations, and DDCB execution with user-address fixups.

## Important APIs/Data Structures
Public functions are `genwqe_device_create()` and `genwqe_device_remove()`. File operations are `genwqe_open`, `genwqe_release`, `genwqe_mmap`, `genwqe_ioctl`, and `genwqe_fasync`. Internal state uses `struct genwqe_file`, `struct dma_mapping`, `struct genwqe_mem`, `struct genwqe_bitstream`, and `struct ddcb_requ`.

## Control Flow
Open allocates a per-file object and links it to the card. `mmap` allocates coherent memory, maps it into userspace, and records a raw mapping. DDCB ioctls copy a command from userspace, optionally rewrite ASIV addresses according to ATS flags, create temporary or pinned SGL mappings, execute through `__genwqe_execute_raw_ddcb()`, clean up fixups, and copy modified output fields back. Flash operations process the image in 256 KiB DMA chunks through `SLCMD_MOVE_FLASH`. Removal warns async listeners, may send SIGKILL to openers, checks the cdev refcount, then destroys debugfs/device/cdev resources.

## Dependencies
Depends on GenWQE DDCB queue APIs, SGL and DMA helpers from `card_utils.c`, ioctl ABI structures from `linux/genwqe/genwqe_card.h`, PCI channel state, fasync, cdev, VMA operations, and Linux user-copy APIs.

## Integration Points
Created as `/dev/genwqe%u_card` by `device_create_with_groups()` with sysfs groups from `card_sysfs.c`. It is the main userspace entry for accelerator commands and flash management.

## Risks
User memory handling is complex: raw mappings, pinned mappings, and temporary SGL mappings must be paired with cleanup. ASIV fixups mutate the command copy, so only selected fields are copied back. Removal can panic on unexpected cdev references and can kill userspace processes. Register writes and raw DDCB execution are privileged, but read paths still expose MMIO.

## Test/Build Signals
Build signals include successful cdev and ioctl ABI compilation. Runtime validation includes open/close without leaked mappings, mmap/unmap cleanup, successful `GENWQE_PIN_MEM`, `GENWQE_EXECUTE_DDCB`, register read/write permission checks, flash read/update return codes, and orderly removal with no pending cdev refs.
