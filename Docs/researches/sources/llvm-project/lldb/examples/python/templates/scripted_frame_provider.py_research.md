# Research: sources/llvm-project/lldb/examples/python/templates/scripted_frame_provider.py

## Purpose
`templates/scripted_frame_provider.py` defines the abstract base class for LLDB scripted frame providers. These providers can augment, replace, duplicate, or synthesize stack frames for a thread.

## Important APIs and Data Structures
`ScriptedFrameProvider` is an `ABCMeta` class. Static methods include `applies_to_thread(thread)`, which defaults to true for all threads; abstract `get_description()`; and `get_priority()`, which defaults to `None` for LLDB's lowest-priority behavior. The constructor accepts an `SBFrameList` and `SBStructuredData`, validates them, and caches `input_frames`, `args`, `thread`, `process`, and `target`.

The abstract `get_frame_at_index(index)` returns one of several frame descriptions: an integer input-frame index to forward an existing frame, a `ScriptedFrame` object for full control, a dictionary with at least `idx` and `pc` for a synthetic frame, or `None` to end the frame list.

## Control Flow
LLDB first calls `applies_to_thread()` before instantiating a provider for a thread. Providers are ordered by priority. After construction, LLDB lazily asks for frames by increasing index through `get_frame_at_index()` until `None` is returned. The provider may use the lazily materialized input frame list to map or synthesize frames.

## Dependencies
The template depends on `ABCMeta`, `abstractmethod`, and `lldb`. It validates `lldb.SBFrameList` and `lldb.SBStructuredData` instances.

## Integration Points
Providers can be registered with `target frame-provider register -C <module>.<Class>` or `SBThread.RegisterScriptedFrameProvider`. The base class is designed for LLDB's stack-frame construction pipeline and expression-evaluation restrictions while a provider is active.

## Risks
Subclasses must avoid changing process state while constructing frames; the docstring notes that stepping/resuming or broad expression evaluation can be unsafe. Returning malformed dictionaries, unstable frame counts, or invalid input-frame indexes can break backtraces. Priority conflicts between multiple providers need deliberate handling.

## Test/Build Signals
No concrete tests are included. Validation should register a minimal provider, run `bt`, verify forwarded and synthetic frames, test `applies_to_thread()` filtering, and confirm `None` terminates enumeration without infinite frame growth.
