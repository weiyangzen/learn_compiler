# Research: sources/llvm-project/lldb/examples/python/templates/scripted_thread_plan.py

## Purpose

`scripted_thread_plan.py` is a minimal Python template for LLDB scripted thread plan plugins. It documents and implements the callback surface that lets Python customize stepping behavior for a stopped live process.

## Important APIs and Data Structures

- `ScriptedThreadPlan` stores the underlying `lldb.SBThreadPlan`.
- `explains_stop(event)` tells LLDB whether this plan claims a stop event.
- `is_stale()` lets LLDB pop plans that are no longer relevant.
- `should_stop(event)` decides whether execution should return to the user and marks the plan complete by default.
- `should_step()` requests instruction stepping by default.
- `stop_description(stream)` can write a custom completion reason to an `SBStream`.

## Control Flow

LLDB constructs the class after a valid process stops and gives it the `SBThreadPlan` pushed onto the plan stack. On each stop, LLDB asks plans from youngest to oldest whether they explain the stop. A claimed stop then flows through staleness and `should_stop` decisions. The default implementation claims stops, is never stale, completes immediately on `should_stop`, returns control to the user, and otherwise requests single-instruction stepping.

## Dependencies

The template depends on LLDB's Python module, especially `SBThreadPlan`, `SBEvent`, and `SBStream`. It imports `abstractmethod` but does not mark any methods abstract, so the base class can be instantiated as a simple default plan.

## Integration Points

This class is used as the base for Python plugins registered through LLDB scripted thread plan support. Subclasses override decision methods while still using `self.thread_plan` to call APIs such as `SetPlanComplete`.

## Risks

The default plan completes on the first `should_stop` call, so it is a demonstration rather than useful stepping logic. A subclass that incorrectly claims stops can hide older plans. A plan that forgets to call `SetPlanComplete(True)` may keep running longer than intended. `stop_description` is a no-op unless explicitly implemented.

## Test/Build Signals

Signals include successful import in LLDB, successful construction with a real `SBThreadPlan`, expected stepping decisions during a stopped process, plan completion after `should_stop`, and correct custom stop descriptions when subclasses implement `stop_description`.
