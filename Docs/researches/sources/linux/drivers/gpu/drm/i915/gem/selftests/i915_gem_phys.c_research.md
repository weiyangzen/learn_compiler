# Research: sources/linux/drivers/gpu/drm/i915/gem/selftests/i915_gem_phys.c

## Purpose
This mock selftest exercises the `i915_gem_object_phys` path by converting a shmem GEM object to physically contiguous backing and validating key state changes.

## Important APIs/Data Structures
The single subtest is `mock_phys_object()`, exported through `i915_gem_phys_mock_selftests()`. It uses `i915_gem_object_create_shmem()`, `i915_gem_object_attach_phys()`, `i915_gem_object_has_struct_page()`, `obj->mm.pages_pin_count`, and `i915_gem_object_set_to_gtt_domain()`.

## Control Flow
The runner creates a mock GEM device, runs `mock_phys_object()`, and destroys the device. The subtest creates one page of shmem, checks it initially has struct pages, attaches physical backing while locked, verifies it no longer reports struct pages, confirms physical pages are pinned, then dirties the object via a GTT-domain transition so put-pages must copy data back.

## Dependencies
The file depends on the i915 selftest harness, mock GEM device support, shmem object creation, GEM object locking, physical attachment, and domain transition APIs.

## Integration Points
It integrates with GEM object backing-store transitions and cleanup, especially the copy-back path for dirty physical objects when the object is released.

## Risks
The test is narrow but sensitive to changes in what `has_struct_page` means for physical objects. It also relies on `pages_pin_count` being updated by attach-phys.

## Test/Build Signals
Build signals are successful mock GEM and phys object API linkage. Runtime pass signals are no attach failure, `has_struct_page` flipping from true to false, nonzero physical page pin count, and successful dirty GTT-domain transition.
