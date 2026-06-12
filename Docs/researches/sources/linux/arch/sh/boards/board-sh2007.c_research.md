# Research: sources/linux/arch/sh/boards/board-sh2007.c

## Purpose
Defines SH-2007 board support by registering two SMSC9118 Ethernet devices, one CompactFlash ATA
device, a dummy regulator supply set, and basic bus/IRQ initialization.

## Important APIs/Data Structures
Important pieces are the `dummy_supplies` array, `smsc9118_0_device`, `smsc9118_1_device`,
`cf_device`, `sh2007_io_init()`, `sh2007_init_irq()`, and `sh2007_setup()`. The SMSC devices share
one `smsc911x_platform_config` structure.

## Control Flow
Subsystem init registers the fixed supplies and all three platform devices. During machine setup the
file programs the area-5 wait, bus, and pin-control registers for the CompactFlash region, and the
IRQ initializer selects ordinary external IRQ mode.

## Dependencies
Depends on fixed regulators, SMSC911x, `pata_platform`, raw register access, and SH machine-vector
support. The resource windows and event-to-IRQ mappings are fixed board constants.

## Integration Points
Integration is with generic network and ATA platform drivers plus the SH board bring-up sequence.
The board file’s job is to turn its non-discoverable peripherals into probed devices and to ensure
the external bus timings match that expectation.

## Risks
Risks are hardcoded register values and light error handling: the platform-device registration path
does not check the return value in detail, and bus timings are written unconditionally. If the board
wiring differs from the assumed CF or Ethernet layout, failure will show up only later during device
probe.

## Test/Build Signals
Build signals are the `subsys_initcall()` for I/O device registration and the `mv_sh2007` machine
vector. There are no board-local tests here.
