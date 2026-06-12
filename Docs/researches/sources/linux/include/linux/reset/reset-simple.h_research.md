# Research: sources/linux/include/linux/reset/reset-simple.h

## Purpose
This header defines the common state for simple memory-mapped reset controllers. It packages a spinlock, MMIO base, reset controller registration object, active-low policy, status polarity, and reset pulse delay for drivers that can share `reset_simple_ops`.

## Important APIs/data structures
`struct reset_simple_data` contains `lock`, `membase`, `rcdev`, `active_low`, `status_active_low`, and `reset_us`. The header also declares `extern const struct reset_control_ops reset_simple_ops`.

## Control flow
The header itself has no executable flow. A simple reset controller driver fills `reset_simple_data`, initializes the lock and `rcdev`, sets polarity/delay fields, and registers the controller. Consumer calls then dispatch through `reset_simple_ops` to manipulate MMIO bits.

## Dependencies
It includes IO, reset-controller, and spinlock headers. It depends on the reset provider API for `reset_controller_dev` and `reset_control_ops`.

## Integration points
It integrates simple SoC reset drivers with the generic reset controller framework. The `rcdev` member embeds provider registration state directly in the simple-controller private data.

## Risks
Incorrect polarity fields invert reset behavior. A zero `reset_us` indicates reset operation is unsupported for pulse-style reset, which consumers may not expect. Register read-modify-write cycles require the lock to avoid bit races.

## Test/build signals
Signals include builds of simple reset controller drivers, provider registration, assert/deassert/status tests with active-high and active-low configurations, reset pulse timing checks, and concurrent consumer access tests.
