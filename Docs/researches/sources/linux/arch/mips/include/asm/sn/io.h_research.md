# Research: sources/linux/arch/mips/include/asm/sn/io.h

## Purpose
This header defines SGI SN hub I/O translation-table and widget-address helpers, mainly for programming ITTE entries that map big-window accesses toward memory or external widgets.

## Important APIs/Data Structures
The key macros describe the IIO ITTE register layout: `IIO_ITTE_BASE`, `IIO_ITTE(bigwin)`, field widths and masks for offset/widget/IOSP, and helper operations `IIO_ITTE_PUT`, `IIO_ITTE_DISABLE`, and `IIO_ITTE_GET`. The file also exposes `IIO_IOPRB(_x)` to compute the PRB register address for a widget number.

## Control Flow
There is no executable function body, but `IIO_ITTE_PUT` embodies the programming sequence by composing the selected big-window index, mapping type, widget ID, and translated address bits into the value written to the remote hub register. Compile-time inclusion of `asm/sn/sn0/hubio.h` under `CONFIG_SGI_IP27` supplies the dependent constants used in those calculations.

## Dependencies
The header depends on platform hub-I/O definitions such as `BWIN_SIZE_BITS`, `REMOTE_HUB_S`, `REMOTE_HUB_PTR`, `HUB_WIDGET_ID_MIN`, and `IIO_IOPRB_0`, which come from the selected SN hub headers. It is therefore not standalone despite having only one conditional include.

## Integration Points
Big-window setup, hub PIO routing, and external widget access paths integrate through these macros. Code that maps I/O space into a hub window or disables a stale window uses exactly the value-construction helpers defined here.

## Risks
Window-mapping bugs are severe because they redirect an entire address aperture. The `IIO_ITTE_DISABLE` macro is terse and easy to misuse because it is itself layered on `IIO_ITTE_PUT`. A wrong widget ID, offset shift, or memory-versus-I/O bit will not fail type-checking; it will misroute hub traffic.

## Test/Build Signals
Build signal: successful compilation of SGI SN hub-I/O management code. Runtime signals are correct big-window translations, successful access to intended widgets, and safe disablement of unused windows without stray device traffic.
