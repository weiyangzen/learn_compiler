# Research: sources/linux/drivers/gpu/drm/xe/tests/xe_pci_test.c

## Purpose
This KUnit file validates the fake PCI data and platform descriptor generators provided by `xe_pci.c`.

## Important APIs/Data Structures
It defines `check_graphics_ip()`, `check_media_ip()`, and `check_platform_desc()` and uses parameter generators `xe_pci_graphics_ip_gen_param`, `xe_pci_media_ip_gen_param`, and `xe_pci_fake_data_gen_params`.

## Control Flow
Each parameterized test obtains the current parameter from KUnit, checks descriptor/IP consistency and expected platform fields, and reports failures through KUnit expectations. The suite registers as `xe_pci`.

## Dependencies
It depends on KUnit, fake PCI test headers, Xe PCI descriptors, and the generator exports from `xe_pci.c`.

## Integration Points
This is a normal fake-data validation suite built through `xe_test.o`, ensuring the shared fake platform infrastructure remains coherent for other tests.

## Risks
If fake-data generators omit a real platform or encode a wrong generation/step, many dependent tests may silently miss coverage.

## Test/Build Signals
Suite name is `xe_pci`. Passing signals include consistent graphics IP, media IP, and platform descriptor metadata across all generated parameters.
