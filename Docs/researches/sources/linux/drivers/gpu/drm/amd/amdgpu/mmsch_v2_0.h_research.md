# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/mmsch_v2_0.h

## Purpose
This header defines MMSCH 2.0 register offsets and the v2.0 command-table ABI for media scheduler firmware initialization, including GPUIOV and VF mailbox register definitions.

## Important APIs/Data Structures
The first half provides `mmMMSCH_*` register offsets and base indices for ucode/SRAM access, interrupts, VF context/GP commands, mailbox registers, GPUIOV scheduler blocks, scratch registers, VFID FIFOs, and VM busy status. The ABI portion defines `MMSCH_VERSION`, `enum mmsch_v2_0_command_type`, `mmsch_v2_0_init_header`, command header structs, command payload structs, inline insertion helpers, and insertion macros.

## Control Flow
The inline helpers copy a direct command into the caller's table pointer. Macros advance `init_table` and `table_size` after each inserted command. There is no hardware execution in the header; the generated table is consumed later by MMSCH firmware or setup code.

## Dependencies
The file assumes integer typedefs and `memcpy()` are available from surrounding kernel includes. Register names are local constants rather than generated from a separate included offset header.

## Integration Points
AMDGPU media-engine setup uses this header to address MMSCH registers and construct v2.0 firmware initialization tables. VF mailbox and GPUIOV constants integrate with virtualization paths that coordinate media scheduler state.

## Risks
The macros depend on caller-local variable names and do not bounds-check the table buffer. Register offsets are embedded in this header, so they must remain aligned with firmware/hardware definitions. As with other MMSCH headers, C bitfield packing is part of the implicit ABI.

## Test/Build Signals
Compilation of MMSCH v2 table builders and register users validates names and macro expectations. Runtime signals include firmware accepting command tables, expected mailbox responses, and media scheduler state visible through the defined status registers.
