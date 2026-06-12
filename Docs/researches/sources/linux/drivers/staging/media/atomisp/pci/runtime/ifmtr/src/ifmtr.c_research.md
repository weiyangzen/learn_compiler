# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/ifmtr/src/ifmtr.c

## Purpose
This file computes and installs input formatter configuration for incoming sensor, buffered sensor, memory, and raw-copy paths. It handles cropping, Bayer-order compensation, deinterleaving, padding, vector counts, and two-pixels-per-clock split behavior.

## Important APIs/data structures
Public APIs are `ia_css_ifmtr_lines_needed_for_bayer_order()`, `ia_css_ifmtr_columns_needed_for_bayer_order()`, and `ia_css_ifmtr_configure()`. Important data structures include `ia_css_stream_config`, `ia_css_binary`, and `input_formatter_cfg_t`. Internal helpers are `ifmtr_start_column()`, `ifmtr_input_start_line()`, and `ifmtr_set_if_blocking_mode()`.

## Control flow
Configuration chooses dimensions from the binary or stream config, selects the formatter config index from CSI port or memory mode, computes Bayer start line/column, then switches on input format to derive deinterleaving, widths, vector counts, buffer offsets, and line widths. It builds A and optional B formatter configs and sends them to SP with `sh_css_sp_set_if_configs()`.

## Dependencies
It uses ISP vector constants, input formatter alignment/reset APIs, SP configuration calls, and CSS stream/binary format enums.

## Integration points
This sits in the stream/binary setup path before SP starts processing. It coordinates with input-buffer definitions and the SP group's input formatter config storage.

## Risks
The calculations are dense and format-specific. Risks include invalid `width_a == 0`, incorrect left-padding inversion, shared global reset state, and subtle mismatches for RGB/YUV420/two-ppc paths.

## Test/build signals
Build coverage should catch signature or enum drift. Runtime validation should compare generated formatter configs for RAW, RGB, YUV420 legacy/non-legacy, YUV422, binary, memory mode, continuous copy, and two-ppc cases.
