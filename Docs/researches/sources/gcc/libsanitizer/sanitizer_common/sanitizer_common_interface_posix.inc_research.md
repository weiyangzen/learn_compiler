# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_common_interface_posix.inc

## Purpose
This include extends the sanitizer-common interface list with weak POSIX-only symbolization callbacks. It isolates optional symbolization entry points from the core cross-platform API list.

## Important APIs/Data Structures
It contains weak interface entries for `__sanitizer_symbolize_code`, `__sanitizer_symbolize_data`, `__sanitizer_symbolize_frame`, `__sanitizer_symbolize_demangle`, `__sanitizer_symbolize_flush`, and the two symbolizer configuration hooks.

## Control Flow
Like the main interface list, this file has no executable logic. The includer supplies the macro meaning, and the macro list expands into declarations or registrations.

## Dependencies
It depends on the same `INTERFACE_WEAK_FUNCTION` macro contract as `sanitizer_common_interface.inc`, plus the surrounding build logic that chooses the POSIX-only list.

## Integration Points
Consumers that need optional POSIX symbolizer hooks include this list alongside the base interface list to stay synchronized with the runtime's exported weak symbols.

## Risks
The main risk is API skew between the weak symbolizer callbacks declared here and the runtime implementations that may or may not provide them. Because the functions are weak, failures can look like missing optional functionality rather than immediate link errors.

## Test/Build Signals
This file is compile-time metadata only. Correct build behavior is signaled by successful declaration/export generation on POSIX targets.
