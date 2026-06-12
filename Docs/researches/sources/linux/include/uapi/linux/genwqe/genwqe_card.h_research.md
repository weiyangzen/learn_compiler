# Research: sources/linux/include/uapi/linux/genwqe/genwqe_card.h

## Purpose
This header exposes the user ABI for IBM GenWQE accelerator cards. It defines device names, register offsets, command descriptor layouts, memory pinning records, card state values, bitstream transfer descriptors, and ioctls for register access, DDCB execution, and SLU image handling.

## Important APIs and Data Structures
Register constants cover SLU, HSU, APP, queue, flash, trap, and diagnostic spaces. `struct genwqe_reg_io` describes register reads and writes. DDCB support is centered on `struct genwqe_ddcb_cmd`, `DDCB_*` return/status constants, ASIV/ASV lengths, and optional debug data. `struct genwqe_mem` pins user buffers, `struct genwqe_bitstream` describes flash or bitstream movement, and `enum genwqe_card_state` reports card readiness.

## Control Flow
User space opens the GenWQE device, optionally reads card state and registers, pins memory needed by a DDCB, fills `struct genwqe_ddcb_cmd`, and submits it through `GENWQE_EXECUTE_DDCB` or `GENWQE_EXECUTE_RAW_DDCB`. Firmware movement uses `GENWQE_SLU_UPDATE` or `GENWQE_SLU_READ` with `struct genwqe_bitstream`.

## Dependencies
The header includes `<linux/types.h>` and `<linux/ioctl.h>` for fixed-width types and ioctl encoding. It otherwise describes device-specific hardware ABI.

## Integration Points
It integrates with the GenWQE character-device driver and accelerator user libraries that issue DDCBs. The constants mirror hardware register maps and service-layer command semantics.

## Risks
This ABI exposes low-level hardware controls. Incorrect register offsets, DDCB flags, ATS layout, pinned memory length, or flash command flags can fail commands or affect device state. Struct layout changes would break existing user tools.

## Test and Build Signals
Build coverage is provided by compiling UAPI users against the ioctl and struct definitions. Runtime signals include successful card-state reads, register access with expected widths, memory pin/unpin round trips, DDCB completion with `DDCB_RETC_COMPLETE`, and controlled SLU read/update behavior.
