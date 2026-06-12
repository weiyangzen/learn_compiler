# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/anr/anr_2/ia_css_anr2_table.host.h

## Purpose
This header declares the ANR2 default threshold table.

## Important APIs/Data Structures
It declares `extern const struct ia_css_anr_thres default_anr_thres`.

## Control Flow
There is no implementation flow. Consumers include it to seed ANR2 configuration defaults.

## Dependencies
It includes `ia_css_anr2_types.h`.

## Integration Points
Included by `ia_css_anr2.host.h`, connecting default table data to the ANR2 host encoder path.

## Risks
Symbol mismatch with the table implementation causes link failure. Since only one global default is declared, platform-specific tuning would need additional selection logic elsewhere.

## Test/Build Signals
Build validates declaration and definition consistency. Runtime signal is default threshold availability during ISP parameter initialization.
