# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn20/display_mode_vba_20.h

## Purpose

This header exposes the public DCN 2.0 display mode VBA entry points implemented by `display_mode_vba_20.c`. It is intentionally minimal: the header does not define data structures, constants, or inline logic. Instead, it provides declarations for the two functions that other display mode library code can call to validate and recalculate DCN 2.0 display configurations.

## Important APIs and Data Structures

- `void dml20_recalculate(struct display_mode_lib *mode_lib);`
  - Recomputes derived DCN 2.0 mode state for an already populated `struct display_mode_lib`.
  - The implementation updates `mode_lib->vba` with pipe configuration, clocks, bandwidths, prefetch data, watermarks, DRAM clock-change support, XFC fields, and immediate flip support.

- `void dml20_ModeSupportAndSystemConfigurationFull(struct display_mode_lib *mode_lib);`
  - Runs the full mode support and SOC configuration validation flow for DCN 2.0.
  - The implementation selects a valid voltage/SOC state and writes validation status, pipe counts, clock requirements, DSC/ODM decisions, output BPP, return bandwidth, and support flags into `mode_lib->vba`.

- `struct display_mode_lib`
  - This header uses the type in function prototypes but does not define it. Any including translation unit must already have, or indirectly obtain, the declaration/definition from the common display mode library headers.

## Control Flow

The header itself has no executable control flow. Its only control-flow role is compile-time interface exposure:

1. The include guard `_DCN20_DISPLAY_MODE_VBA_H_` prevents duplicate declarations.
2. Translation units include this header to call the DCN 2.0 VBA functions.
3. Runtime control passes into `display_mode_vba_20.c` through either `dml20_recalculate()` or `dml20_ModeSupportAndSystemConfigurationFull()`.

The usual call relationship inferred from the implementation is that full validation chooses supported mode/SOC state, while recalculation refreshes derived values after mode inputs or selected state are known.

## Dependencies

- The function prototypes depend on `struct display_mode_lib` being visible as a type name. This header does not include `display_mode_lib.h` directly, so include order matters unless another included header has already declared the struct.
- The implementation file includes `../display_mode_lib.h`, this header, and `../dml_inline_defs.h`; consumers of the header need only satisfy the `struct display_mode_lib` type requirement before calling the functions.

## Integration Points

- This header is the stable local interface for DCN 2.0 display mode VBA implementation.
- DCN version-specific dispatch or initialization code can include this header to connect DCN 2.0 mode validation/recalculation into the broader display mode library.
- All data transfer occurs through the `mode_lib` pointer. The API is in-place and stateful; callers should not expect return codes from these functions.

## Risks

- Because no common header is included here, a source file that includes only this header without a prior declaration of `struct display_mode_lib` may fail to compile or receive a prototype-scope struct declaration that is incompatible with the intended definition.
- The APIs return `void`, so callers must inspect `mode_lib->vba` fields such as validation status and selected voltage/support flags to determine success or failure.
- The header does not document required preconditions for initialized `mode_lib->vba` fields. Misordered calls or partially initialized input state can produce invalid calculations in the implementation.
- The interface is broad despite having only two functions because `struct display_mode_lib` carries a large mutable state surface. Adding fields or changing semantics in the common DML structures can affect these entry points without changing this header.

## Test and Build Signals

- Compile users of the header with `display_mode_vba_20.c` linked in to confirm both symbols resolve.
- Include-order tests should verify that real call sites include the common display mode definitions before or along with this header so `struct display_mode_lib` is the intended type.
- Functional tests should not target the header alone; they should call the declared functions with representative initialized `display_mode_lib` objects and validate the resulting `vba` state.
- ABI/API stability signals are simple: the header should continue exposing exactly these DCN 2.0 entry points unless the versioned DML dispatch layer is updated at the same time.
