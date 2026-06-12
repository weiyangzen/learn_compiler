# Research: sources/linux/drivers/gpu/drm/radeon/cik.h

## Purpose

`cik.h` is the private Radeon-driver interface header for CIK-family GPU support. It does not define register values or implement behavior; it exposes CIK helper entry points that other Radeon translation units can call for RLC safe-mode transitions, memory-controller firmware loading, clock-gating updates, soft-reset checks, command-submission buffer setup, and SDMA lifecycle management.

## Important APIs/Data Structures

- Forward declaration: `struct radeon_device`.
- RLC and firmware helpers: `cik_enter_rlc_safe_mode()`, `cik_exit_rlc_safe_mode()`, and `ci_mc_load_microcode()`.
- Power/reset and command-submission helpers: `cik_update_cg()`, `cik_gpu_check_soft_reset()`, `cik_init_cp_pg_table()`, `cik_get_csb_size()`, and `cik_get_csb_buffer()`.
- SDMA lifecycle helpers: `cik_sdma_resume()`, `cik_sdma_enable()`, and `cik_sdma_fini()`.

## Control Flow

There is no executable control flow in this header. Runtime control flow is defined by its implementers and callers: hardware setup code can enter RLC safe mode before touching sensitive registers, resume SDMA after firmware is available, enable or halt SDMA engines during suspend/reset paths, and query soft-reset status when deciding whether a block is locked up.

## Dependencies

The header depends on the including context to provide `u32` and `bool`, normally through Radeon/Linux kernel headers. It intentionally forward-declares `struct radeon_device` to avoid pulling in the full device definition. Its declarations are implemented across CIK Radeon source files, including the SDMA implementation for the SDMA functions.

## Integration Points

This header is a small cross-module contract for CIK GPU support. `cik_sdma.c` includes it for SDMA lifecycle declarations and for the `cik_gpu_check_soft_reset()` dependency used by SDMA lockup detection. Other Radeon CIK files can include it to coordinate RLC safe-mode, MC microcode, clock gating, and command-submission buffer handling without sharing full implementation details.

## Risks

The declarations must stay synchronized with their implementation signatures or the driver will fail to build. Because the header exposes hardware-control routines without documenting required ordering, callers must know when the GPU is halted, in safe mode, or ready for command submission. The SDMA declarations cover only lifecycle entry points here; additional SDMA packet and test functions are exported by implementation files or other headers.

## Test/Build Signals

Compile success validates that `u32`, `bool`, and `struct radeon_device` usage match the surrounding kernel/Radeon context. Link success validates that each declared function has a matching implementation in the CIK Radeon objects. Runtime signals are indirect: successful CIK initialization, suspend/resume, soft-reset handling, and SDMA bring-up indicate that consumers observe the expected call ordering.
