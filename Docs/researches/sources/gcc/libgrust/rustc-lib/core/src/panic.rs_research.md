# Research: sources/gcc/libgrust/rustc-lib/core/src/panic.rs

## Purpose
`panic.rs` defines the core panic metadata types exposed by `libcore`: `PanicInfo<'a>` and `Location<'a>`. The file does not perform panicking itself; it packages payload, formatting message, and caller location so higher layers or a panic handler can render or process failures consistently.

## Important APIs/data structures
- `#[lang = "panic_info"] pub struct PanicInfo<'a>` stores:
  - `payload: &'a (dyn Any + Send)`
  - `message: Option<&'a fmt::Arguments<'a>>`
  - `location: &'a Location<'a>`
- Internal constructors/mutators:
  - `PanicInfo::internal_constructor`
  - `PanicInfo::set_payload`
- Public inspection APIs:
  - `payload()`
  - unstable `message()`
  - `location()`
- `#[lang = "panic_location"] pub struct Location<'a>` stores `file`, `line`, and `col`.
- `Location` exposes `caller()` plus accessors `file()`, `line()`, `column()` and `Display`.
- `unsafe trait BoxMeUp` is an unstable internal trait used by panic infrastructure to abstract “boxing” payload-like values outside `libcore`.

## Control flow
- `PanicInfo` instances are built first with a dummy payload through `internal_constructor`; later stages can inject the real payload with `set_payload`.
- `location()` currently always returns `Some(&Location)`, but the comment explicitly notes downstream hooks depend on that assumption.
- `fmt::Display for PanicInfo` renders in a priority order:
  - use `message` when present
  - else try a `&'static str` payload
  - always append `location`
- `Location::caller()` delegates directly to `crate::intrinsics::caller_location()` and relies on `#[track_caller]` propagation to walk outward to the first non-tracked frame.

## Dependencies
- Depends on `crate::any::Any` for erased payload typing.
- Depends on `crate::fmt` for message storage and display formatting.
- Depends on compiler support via `#[lang = "panic_info"]`, `#[lang = "panic_location"]`, `#[track_caller]`, and const-intrinsic hooks.

## Integration points
- Consumed by `core::panicking` when it needs to route `panic!` calls into the actual panic handler.
- The panic hook API in `std` receives `PanicInfo`, so this file defines a cross-layer contract from `libcore` up into `std`.
- `Location::caller()` is used broadly by panic and diagnostics code to attribute failures to the user callsite rather than helper wrappers.
- Formatting behavior here affects the default presentation of panic output when higher layers choose to print `PanicInfo` or `Location`.

## Risks
- `PanicInfo` payload handling is intentionally constrained in `libcore`; it cannot allocate, so boxed or owned payload semantics must be completed in upper layers.
- Comments document that changing `location()` to sometimes return `None` would require coordinated changes elsewhere; this is a hidden compatibility point.
- `Location::file()` returns `&str`, not `&Path`, so consumers can make incorrect portability assumptions if they treat it like a runtime filesystem path.
- `BoxMeUp` is unstable and unsafe, so misuse in surrounding panic machinery could create ownership or type-erasure bugs.

## Test/build signals
- The file has multiple rustdoc examples, especially `should_panic` examples showing panic-hook usage and caller tracking.
- Language-item attributes indicate the compiler expects these exact types and entry points.
- There are no inline unit tests in this file; correctness is signaled mainly by rustdoc coverage and by compiler/runtime dependence on these lang items.
