# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/pp_overdriver.h

## Purpose

`pp_overdriver.h` declares the data contract for PowerPlay overdriver default fuse lookup. It defines the coefficient container shared with `pp_overdriver.c` and exposes the lookup API.

## Important APIs/Data Structures

- `struct phm_fuses_default`: stores a 64-bit `key` and three voltage/frequency table coefficient groups:
  - `VFT2_m1`, `VFT2_m2`, `VFT2_b`
  - `VFT1_m1`, `VFT1_m2`, `VFT1_b`
  - `VFT0_m1`, `VFT0_m2`, `VFT0_b`
- `pp_override_get_default_fuse_value(uint64_t key, struct phm_fuses_default *result)`: fills `result` with the table entry matching `key`.

## Control Flow

The header itself has no executable control flow. It establishes an include guard, imports Linux integer/kernel definitions, defines the fuse table record layout, and declares the external lookup routine implemented by `pp_overdriver.c`.

## Dependencies

- `<linux/types.h>` supplies `uint64_t` and `uint32_t`.
- `<linux/kernel.h>` is included for kernel-side definitions used by surrounding PowerPlay code.
- The implementation depends on this exact field order for static table initializers.

## Integration Points

Callers include this header when they need the default fuse lookup API or need to allocate/pass `struct phm_fuses_default`. The header is tightly paired with `pp_overdriver.c`; changing the struct layout requires updating the initializer table and every consumer that interprets VFT coefficient fields.

## Risks

- The header does not document units or fixed-point interpretation for the coefficient fields, so downstream code must already know the VFT encoding.
- The API uses an output pointer without nullability guidance.
- The `extern` declaration exposes a broad global symbol; there is no ASIC selector in the signature, so callers must ensure the key/table relationship is appropriate.

## Test/Build Signals

- Header self-consistency is checked by compiling `pp_overdriver.c`.
- Consumers should build without duplicate or conflicting declarations of `struct phm_fuses_default`.
- API-level tests can verify that callers pass a writable `struct phm_fuses_default` and correctly handle the function's `0`/`-EINVAL` return convention.
