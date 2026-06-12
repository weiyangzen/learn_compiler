# Research: sources/linux/arch/arm64/kernel/pi/patch-scs.c

## Purpose
- Implements early-boot shadow call stack patching for position-independent arm64 startup code by scanning `.eh_frame` CFI and replacing `PACIASP`/`AUTIASP` with SCS push/pop sequences.
- Exposes `scs_patch()` as a validation-and-apply entry point used before the normal kernel is fully relocated and initialized.

## Important APIs/Data Structures
- `bool dynamic_scs_is_enabled`: global state toggled when the parser finds compatible unwind metadata.
- `struct eh_frame`: compact local model for CIE/FDE records used by the minimal DWARF parser.
- `scs_patch_loc(u64 loc)`: swaps PAC instructions for `SCS_PUSH`/`SCS_POP` and performs cache maintenance.
- `scs_patch(const u8 eh_frame[], int size, bool skip_dry_run)`: top-level parser/patcher returning early-boot error codes.

## Control Flow
- `scs_patch()` walks the CFI stream frame by frame, validates CIE layout and augmentation, then dispatches each FDE to `scs_handle_fde_frame()`.
- `scs_handle_fde_frame()` interprets location-advancing CFA opcodes, tracks the current code location, and patches the instruction immediately preceding `DW_CFA_negate_ra_state`.
- A dry run can be performed first; the real pass only runs when metadata is well formed unless explicitly skipped.

## Dependencies
- Depends on `asm/scs.h` for SCS encodings and `pi.h` for early-boot helpers.
- Uses endian helpers, cache maintenance alternatives, and compile-time feature checks from the arm64 early boot environment.

## Integration Points
- Consumed by the arm64 position-independent boot path alongside relocation code in the `pi/` directory.
- Couples unwind metadata emitted by the toolchain with runtime instruction patching, so compiler/linker output shape matters.

## Risks
- The parser is intentionally minimal; unexpected DWARF augmentation or malformed FDE records cause boot-time failure paths.
- Incorrect location tracking would patch the wrong instruction in executable text very early in boot.
- Cache maintenance is architecture-sensitive; stale I-cache or D-cache visibility would make patched code unreliable.

## Test/Build Signals
- Built as part of the arm64 PI startup objects, not as a standalone test binary.
- Error returns such as `EDYNSCS_INVALID_FDE_AUGM_DATA_SIZE` and the `skip_dry_run` mode are the main validation hooks visible in this file.

