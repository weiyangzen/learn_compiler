# Research: sources/linux/drivers/gpu/drm/radeon/cik_reg.h

## Purpose

`cik_reg.h` defines a compact set of CIK register addresses, bitfield helpers, and watchpoint data structures used by Radeon CIK display, shader/debug, compute-queue, and SDMA-RLC code. It is a register contract header, not an implementation file.

## Important APIs/Data Structures

- Display register definitions cover HPD GPIO registers, graphics plane control (`CIK_GRPH_CONTROL` and format/tiling bitfields), cursor control/address/position registers, alpha control, and line-buffer format/desktop-height registers.
- Shader/debug definitions include SQ indirect register access registers and TCP watchpoint address/control registers.
- SDMA RLC/queue definitions include `SDMA0_RLC0_RB_*`, `SDMA0_RLC0_IB_*`, doorbell, virtual-address, APE1, watermark, and top-level `SDMA0_CNTL`/`SDMA1_CNTL` addresses.
- Watchpoint constants include `MAX_TRAPID`, `MAX_WATCH_ADDRESSES`, `ADDRESS_WATCH_REG_*`, and address-mask extension helpers.
- `union TCP_WATCH_CNTL_BITS` gives a 32-bit view of the TCP watch control register with fields for mask, VMID, ATC, mode, and valid.

## Control Flow

There is no executable control flow. Consumers compose register values using the macros, write them through Radeon register accessors, and may decode or construct TCP watchpoint control words through the union. SDMA RLC queues and display/cursor setup code rely on the constants to select the correct register addresses and bit positions.

## Dependencies

The header assumes fixed-width integer types such as `uint32_t` are available from the including context. It does not include other headers. Its register addresses and bit layouts must align with CIK hardware documentation and with the broader Radeon register-access macros used elsewhere.

## Integration Points

Display paths use the graphics plane and cursor macros to program scanout and pointer state. Debug/trap paths can use TCP watchpoint definitions to program address watch registers. Compute or SDMA queue setup can use the `SDMA0_RLC0_*` register offsets and doorbell/VMID helpers. The file complements the larger `cikd.h`, which carries broader CIK register and packet definitions used by SDMA and command processor code.

## Risks

Register headers encode hardware truth directly; incorrect shifts, masks, or addresses can silently program the wrong hardware field. Several macros accept unmasked values except where explicitly masked, so callers must pass values in range. The TCP watchpoint union uses C bitfields, whose layout is compiler and endian sensitive, so it is safest only in the kernel build assumptions used by this driver. SDMA RLC queue definitions here are separate from the gfx SDMA definitions in `cikd.h`, which increases the chance of using the wrong register family.

## Test/Build Signals

Build success validates only that macros and `uint32_t` are visible. Runtime signals are hardware-specific: correct display scanout and cursor behavior, functional debug watchpoints, and successful SDMA/compute queue setup indicate that address and bitfield definitions match the ASIC. Failures often appear as blank display planes, incorrect cursor formats, missed watchpoint traps, or queue bring-up faults.
