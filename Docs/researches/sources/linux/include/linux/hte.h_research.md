# Research: sources/linux/include/linux/hte.h

## Purpose
This header defines the Hardware Timestamping Engine provider and consumer APIs for timestamping signal edges on hardware lines.

## Important APIs/Data Structures
Important definitions include `enum hte_edge`, `enum hte_return`, `struct hte_ts_data`, `struct hte_clk_info`, primary and secondary callback typedefs, `struct hte_line_attr`, `struct hte_ts_desc`, `struct hte_ops`, and `struct hte_chip`. APIs cover provider registration and timestamp push, line attribute init, descriptor get/put, timestamp request, managed request, request count, enable/disable, and clock source info.

## Control Flow
Providers register an `hte_chip` with translation and operation callbacks. Consumers initialize/request a line descriptor, register callbacks, enable timestamping, receive primary callbacks in non-sleeping context, optionally request secondary sleeping callbacks, and disable/put the descriptor.

## Dependencies
It includes `linux/errno.h` and relies on device, clockid, and OF phandle types from includers/forward declarations.

## Integration Points
GPIO, IRQ, sensor, and timing consumers can use HTE providers to get hardware timestamps with edge selection and clock metadata.

## Risks
Callback context matters: primary callbacks must not sleep. Provider translation must validate logical IDs against `nlines`. Disabled config stubs return `-EOPNOTSUPP`, so consumers must handle unavailable HTE.

## Test/Build Signals
Build with and without `CONFIG_HTE`. Runtime tests should register providers, request DT and platform lines, enable edges, push timestamps, run primary/secondary callbacks, query clock info, and handle provider removal.
