# Research: sources/linux/rust/kernel/irq.rs

## Purpose
This file is the top-level namespace for Rust IRQ abstractions. It exposes registration flags and request/handler types for interrupt handling.

## Important APIs and Data Structures
- `mod flags` defines IRQ request flags.
- `mod request` contains IRQ allocation and handler registration APIs.
- Public re-exports include `Flags`, `Handler`, `IrqRequest`, `IrqReturn`, `Registration`, `ThreadedHandler`, `ThreadedIrqReturn`, and `ThreadedRegistration`.

## Control Flow
There is no runtime control flow in this file. It establishes module boundaries and re-exports.

## Dependencies
It depends on sibling modules `irq/flags.rs` and `irq/request.rs`. Only `irq/flags.rs` was in this work item's source scope; `request.rs` is referenced but not researched here.

## Integration Points
Drivers import IRQ registration and handler traits through `kernel::irq`. This module is the public facade for the lower-level flags and request implementations.

## Risks
Because `request.rs` is not shown in this subset, this file's re-export list must stay consistent with that module. Visibility or naming changes here would affect all IRQ users.

## Test/Build Signals
Build signals are module resolution and successful re-export of request/flag items. Behavioral tests belong to the underlying modules.
