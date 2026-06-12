# Research: sources/linux/drivers/gpu/drm/i915/selftests/i915_vma.c

## Purpose
Tests VMA creation, pinning constraints, rotated/remapped GTT views, partial views, and a live remapped-GTT access path.

## Important APIs/Data Structures
- `i915_vma`, `i915_gtt_view`, `intel_rotation_info`, `intel_remapped_info`: mapping objects and view descriptors.
- Validators: `assert_vma()`, `assert_pin_valid()`, `assert_pin_enospc()`, `assert_pin_einval()`, `assert_partial()`, `assert_pin()`.
- Subtests: `igt_vma_create`, `igt_vma_pin1`, `igt_vma_rotate_remap`, `igt_vma_partial`, `igt_vma_remapped_gtt`.

## Control Flow
Mock tests create objects and VMAs on mock address spaces, then verify object/VMA reference accounting, valid and invalid pin combinations, view size/index calculations for rotated/remapped layouts, and partial mapping constraints. The live test exercises remapped GGTT behavior on real hardware. Mock and live entrypoints dispatch through the common subtest helpers.

## Dependencies
Uses GEM context/internal object helpers, mock context/device/GTT support, scatterlist helpers, prime-number iteration, and selftest infrastructure.

## Integration Points
Registered as `vma` in both mock and live registries. It validates behavior consumed by GTT tests, batch object binding, display-style rotated views, and partial object mapping.

## Risks
Alignment, offset, and size arithmetic is dense and prone to overflow or off-by-one errors. View remapping must match scatterlist page ordering exactly. Pin tests rely on expected `-ENOSPC` versus `-EINVAL` distinctions.

## Test/Build Signals
Failures report mismatched VMA nodes, unexpected pin results, or incorrect remap indices. Build failures indicate drift in VMA, GTT view, or mock GTT helper APIs.
