# Research: sources/linux/tools/testing/selftests/vfio/lib/drivers/ioat/ioat.c

## Purpose
Implements a libvfio driver for Intel IOAT DMA devices, exposing reset/init, DMA memcpy submission/wait, error handling, and MSI generation.

## Important APIs/Data Structures
Defines `struct ioat_state`, `ioat_ops`, probe/init/remove callbacks, channel register helpers, reset/error clear, `ioat_memcpy_start`, `ioat_memcpy_wait`, and `ioat_send_msi`.

## Control Flow
Probe matches Intel SKX IOAT and supported versions. Init enables PCI memory/bus mastering, resets the DMA channel, enables MSI-X vector control, enables all MSI-X vectors, and sets memcpy limits. Memcpy writes a self-referential descriptor address, arms channel control, writes DMA count, then waits for done/suspended or handles halted errors. Remove resets and disables MSI-X.

## Dependencies
Depends on libvfio PCI helpers, IOAT hardware/register headers, BAR0 mapping, PCI config access, MSI-X, and DMA-mapped driver state memory.

## Integration Points
Registered as `ioat_ops` on x86 and selected by generic libvfio driver probing. Supplies DMA and MSI operations for tests that need device-initiated memory access.

## Risks
Busy-wait loops in wait paths have no sleep or timeout in some states. Hardware errors reset the channel and fail the operation. Probe is narrow to one Intel device ID/version set.

## Test/Build Signals
Builds into libvfio on x86. Runtime signal is channel status reaching `DONE` and later `SUSPENDED`, with no channel error registers set.
