# Research: sources/linux/arch/arm/include/asm/bL_switcher.h

## Purpose
Declares the public interface for ARM big.LITTLE switcher support and provides stubbed fallbacks when the switcher is not configured.

## Important APIs/data structures
- `bL_switch_completion_handler` callback type.
- Request APIs `bL_switch_request_cb()` and inline `bL_switch_request()`.
- Notifier event constants `BL_NOTIFY_PRE_ENABLE`, `BL_NOTIFY_POST_ENABLE`, `BL_NOTIFY_PRE_DISABLE`, `BL_NOTIFY_POST_DISABLE`.
- State/query APIs `bL_switcher_register_notifier()`, `bL_switcher_unregister_notifier()`, `bL_switcher_get_enabled()`, `bL_switcher_put_enabled()`, `bL_switcher_trace_trigger()`, `bL_switcher_get_logical_index()`.

## Control flow
When switcher support is present elsewhere, this header provides declarations. Otherwise the inline fallbacks either return benign defaults (`false`, `0`) or `-EUNATCH`, making callers compile without feature-specific `#ifdef`s.

## Dependencies
Depends on generic Linux compiler/types support and on external implementations supplied elsewhere when the switcher feature is enabled.

## Integration points
Serves as the architecture contract for CPU migration/switcher control, notifier registration, and tracing hooks in big.LITTLE-capable ARM systems.

## Risks
Stubbed fallbacks can mask misconfiguration if callers forget to distinguish “feature absent” from “successful no-op.” The API surface implies asynchronous completion and notifier ordering, but those semantics live outside this header.

## Test/build signals
Build signal is that consumers compile regardless of configuration. Runtime behavior differs sharply between real implementations and the stubbed no-op forms.
