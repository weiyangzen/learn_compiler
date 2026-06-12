# Research: sources/linux/drivers/of/unittest-data/Makefile

## Purpose
This Makefile builds devicetree blob objects used by OF unittest and overlay tests. It compiles base testcase data, overlay fixtures, intentionally bad overlays, and static overlay-application build tests.

## Important APIs/data structures
The key make variables are `obj-y`, `obj-$(CONFIG_OF_OVERLAY)`, `DTC_FLAGS_*`, `apply_static_overlay_1`, `apply_static_overlay_2`, `static_test_1-dtbs`, `static_test_2-dtbs`, and `dtb-$(CONFIG_OF_OVERLAY)`.

The listed `.dtbo.o` objects include `testcases.dtbo.o`, the general `overlay.dtbo.o`, numbered overlays, GPIO overlays, PCI overlay data, and bad overlays for duplicate nodes/properties, bad phandles, bad symbols, and unresolved references.

## Control flow
The build always includes `testcases.dtbo.o`. When `CONFIG_OF_OVERLAY` is enabled, it also builds the overlay object set. Several overlays receive `DTC_FLAGS_* += -@` to generate symbols and fixup metadata required by runtime overlay resolution.

The Makefile suppresses selected dtc warnings for testcase data because some malformed or unusual properties are intentional. It then defines static overlay application sets and combines them with `static_base_1.dtb` and `static_base_2.dtb` to produce `static_test_1.dtb` and `static_test_2.dtb`.

## Dependencies
This file depends on the kernel DTB build rules, dtc support for overlay symbols, fdtoverlay-style static application through `*-dtbs` composition, and `CONFIG_OF_OVERLAY` to include overlay-specific artifacts.

## Integration points
`unittest.c` references linked symbols such as `__dtbo_testcases_begin`/`end` and overlay data symbols generated from these objects. `overlay.c` and `resolver.c` are exercised by the generated overlay fixtures at runtime. The static tests provide build-time coverage independent of whether the runtime unittest is executed.

## Risks
Some overlays are intentionally invalid and must not be included in static fdtoverlay application because they are expected to fail at runtime. Forgetting `-@` on overlays that need symbols can break phandle resolution. Adding new test overlays requires keeping object lists, static application lists, and unittest lookup tables synchronized.

## Test/build signals
Successful kernel build of `static_test_1.dtb` and `static_test_2.dtb` indicates that selected overlays can be applied by the build-time overlay tooling. Runtime OF unittest output indicates whether the linked `.dtbo.o` fixtures were found and behaved as expected. The absence of dtc warnings suppressed here is not a correctness signal because the suppressions are intentional.
