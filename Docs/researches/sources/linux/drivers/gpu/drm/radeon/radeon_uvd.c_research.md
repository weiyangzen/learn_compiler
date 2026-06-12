# Research: sources/linux/drivers/gpu/drm/radeon/radeon_uvd.c

## Purpose
- Manages Radeon UVD video decode firmware, memory, session handles, command-stream validation, test messages, power usage, and UPLL clock calculations.
- Loads family-specific UVD firmware, allocates the VCPU BO, and validates user-submitted UVD IBs.
- Provides helper messages used by ring tests and cleanup paths to create or destroy decode sessions.

## Important APIs/Data Structures
- Lifecycle APIs: `radeon_uvd_init()`, `radeon_uvd_fini()`, `radeon_uvd_suspend()`, and `radeon_uvd_resume()`.
- Handle/session APIs: `radeon_uvd_free_handles()`, `radeon_uvd_get_create_msg()`, and `radeon_uvd_get_destroy_msg()`.
- CS validation APIs: `radeon_uvd_cs_parse()`, with helpers for message decode, codec validation, reloc validation, and register packet validation.
- Power/clock APIs: `radeon_uvd_note_usage()`, `radeon_uvd_calc_upll_dividers()`, and `radeon_uvd_send_upll_ctlreq()`.
- `rdev->uvd` stores firmware, VCPU BO CPU/GPU addresses, handle arrays, file ownership, image sizes, max handles, and delayed idle work.

## Control Flow
- Init selects legacy and optional newer firmware by ASIC family, validates headered firmware when present, adjusts max handles by firmware version, allocates/pins/maps the VCPU BO, and clears handle state.
- Resume copies firmware into the mapped VCPU BO and zeroes the remaining stack/heap/session area.
- Suspend and file-close cleanup walk active handles, emit destroy messages, wait for fences, and clear ownership.
- CS parsing enforces 16-dword IB alignment, requires a relocation chunk, parses only packet0 and packet2, accepts writes to UVD command/data/no-op registers, patches reloc addresses, validates buffer sizes and 256 MiB segment boundaries, and requires a message command before other commands.
- Message validation handles create, decode, and destroy messages, enforcing handle ownership and codec-specific DPB/image size constraints.
- Idle work powers UVD down or reschedules while fences remain outstanding; note-usage powers it up and refreshes the idle timer.

## Dependencies
- Depends on Linux firmware/module APIs, DRM logging, `radeon.h`, `radeon_ucode.h`, and `r600d.h` UVD register definitions.
- Uses Radeon BO, IB, fence, CS parser, relocation, power-management, and clock callbacks.
- Uses firmware names declared through `MODULE_FIRMWARE()`.

## Integration Points
- Command submission invokes `radeon_uvd_cs_parse()` for UVD IB validation.
- Ring tests call dummy create/destroy helpers to exercise the UVD ring safely.
- Power management uses handle counts and fence counts to enable/disable UVD clocks or DPM UVD state.
- BO placement code can call `radeon_uvd_force_into_uvd_segment()` to keep UVD buffers inside required 256 MiB windows.

## Risks
- Firmware fallback and header detection must preserve compatibility across legacy and newer Bonaire-style files.
- CS validation is security-sensitive because it patches GPU addresses and validates userspace-provided buffer sizes and session handles.
- UVD requires message and framebuffer buffers in a 256 MiB segment for some commands; placement mistakes can cause firmware faults.
- Handle arrays use atomics for handle slots but also maintain file pointers and image sizes; ownership updates must remain consistent.
- UPLL divider search can fail if requested clocks cannot be represented within hardware constraints.

## Test/Build Signals
- Build validates firmware symbols, UVD register constants, CS parser helpers, and power-management callbacks.
- Runtime signals include firmware load messages, successful UVD ring/IB tests, valid video decode submissions, no handle collision errors, and clock enable/disable behavior around decode activity.
