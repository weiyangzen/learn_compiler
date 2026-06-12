# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/cwsr_trap_handler.h

## Purpose

This header embeds precompiled CWSR trap-handler microcode arrays for multiple AMD GFX generations. KFD uses these dword arrays as trap handler payloads for compute-wave save/restore and related trap handling on supported GPUs.

## Important APIs/Data Structures

- `cwsr_trap_gfx8_hex[]` contains the GFX8 trap handler.
- `cwsr_trap_gfx9_hex[]` contains the GFX9 trap handler.
- `cwsr_trap_nv1x_hex[]` contains the Navi 1x trap handler.
- `cwsr_trap_arcturus_hex[]` contains the Arcturus trap handler.
- `cwsr_trap_aldebaran_hex[]` contains the Aldebaran trap handler.
- `cwsr_trap_gfx10_hex[]` contains the GFX10 trap handler.
- `cwsr_trap_gfx11_hex[]` contains the GFX11 trap handler.
- `cwsr_trap_gfx9_4_3_hex[]` contains the GFX9.4.3 trap handler.
- `cwsr_trap_gfx12_hex[]`, `cwsr_trap_gfx9_5_0_hex[]`, and `cwsr_trap_gfx12_1_0_hex[]` contain newer-generation trap handlers.
- Each payload is a `static const uint32_t` array with raw machine-code dwords.

## Control Flow

- The header itself has no C control flow beyond array definitions.
- Runtime control flow exists inside the embedded GPU ISA blobs, not in the host C source. Host code that includes this header selects the generation-appropriate array and loads it into GPU-accessible trap-handler memory.

## Dependencies

- Requires `uint32_t` to be defined before inclusion.
- The arrays are coupled to KFD trap-handler loading code and to GPU ISA/ABI expectations for each GFX generation.
- Because the payloads are `static const`, including this header in multiple translation units would create separate private copies.

## Integration Points

- KFD debug/trap setup can select these arrays based on device generation.
- Wave save/restore, debugger trap handling, and compute preemption paths depend on the correct trap handler being loaded.
- The AMDKFD Makefile includes debug-related and generation-specific code that is expected to consume these trap payloads elsewhere in the KFD subsystem.

## Risks

- The file is generated or binary-derived in practice; manual edits to individual dwords are high risk and difficult to review.
- Selecting the wrong array for a GPU generation can break trap handling, CWSR, debugging, or queue preemption.
- Payload size and alignment must match the loader's allocation and copy logic.
- There is no metadata in this header describing version, assembler source, checksum, or required firmware/kernel ABI.
- Multiple inclusion in different C files could increase object size due to `static const` duplication.

## Test/Build Signals

- Build signal: any including file must have `uint32_t` in scope.
- Size signal: loader code should use `sizeof(array)` rather than hard-coded byte counts.
- Runtime signal: queue preemption, debugger traps, and wave save/restore should work on every generation represented by an array.
- Regression signal: failures are likely to appear as GPU hangs, failed preemption, broken debugging, or invalid trap behavior rather than host compiler errors.
