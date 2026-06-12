# Research: sources/linux/drivers/net/ethernet/cavium/liquidio/cn23xx_vf_device.h

## Purpose
This header declares the CN23XX VF-specific LiquidIO state and the exported VF setup, PF/VF handshake, FLR request, and output-queue timing helper APIs.

## Important APIs/Data Structures
- `struct octeon_cn23xx_vf` stores the VF `octeon_config` pointer.
- `BUSY_READING_REG_VF_LOOP_COUNT` bounds VF register polling loops.
- `CN23XX_MAILBOX_MSGPARAM_SIZE` defines the handshake parameter payload size copied from mailbox message parameters.
- Declared APIs include `cn23xx_vf_ask_pf_to_do_flr()`, `cn23xx_octeon_pfvf_handshake()`, `cn23xx_setup_octeon_vf_device()`, and `cn23xx_vf_get_oq_ticks()`.

## Control Flow
- The header has no executable control flow.
- Runtime code allocates or casts `oct->chip` as `struct octeon_cn23xx_vf`, fills `conf`, and uses the declared functions during VF initialization and PF coordination.

## Dependencies
- Includes `cn23xx_vf_regs.h` for VF register offsets and bit definitions.
- Depends on including files for declarations of `struct octeon_device` and `struct octeon_config`.

## Integration Points
- Implemented by `cn23xx_vf_device.c` and used by LiquidIO VF bring-up code.
- The mailbox parameter size constant links the header to PF/VF handshake data layout.

## Risks
- The VF APIs assume CN23XX VF register visibility; using them for PF or CN6XXX devices would program the wrong register space.
- Poll-loop limits are hardware-timing sensitive; changing them affects reset robustness and bring-up latency.

## Test/Build Signals
- Header users should compile through `liquidio-core.o` when VF support is enabled.
- Link coverage should confirm the VF setup and handshake symbols resolve for the `liquidio_vf` module path.
