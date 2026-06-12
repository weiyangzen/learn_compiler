# Research: sources/linux/net/core/skb_fault_injection.c

## Purpose

`skb_fault_injection.c` provides a fault-injection hook for SKB head reallocation. It lets tests probabilistically force `pskb_expand_head()` on selected SKBs, optionally filtered by network device name, so networking code can exercise paths that must tolerate SKB data pointer changes.

## Important APIs and Data Structures

- The static `skb_realloc` state contains a `struct fault_attr`, a device-name buffer, and a boolean indicating whether filtering is active.
- `should_fail_net_realloc_skb()` applies the optional device-name filter and generic `should_fail()` policy.
- `skb_might_realloc()` is the exported hook that calls `pskb_expand_head(skb, 0, 0, GFP_ATOMIC)` when failure policy says to perturb the SKB.
- `fail_skb_realloc_setup()` handles the `fail_skb_realloc=` boot parameter.
- `devname_write()` and `devname_read()` implement the debugfs `devname` filter file.
- `fail_skb_realloc_debugfs()` creates the `fail_skb_realloc` debugfs fault-injection directory and the device-name filter entry.

## Control Flow

Boot-time configuration can initialize the generic fault attributes through `fail_skb_realloc=`. During late init, the file creates a debugfs fault-injection directory and a writable `devname` file. Writing a device name resets previous filter state, copies and trims the supplied name, and enables filtering when the resulting string is nonempty. Reading returns the active filter name or EOF when unfiltered.

At runtime, callers invoke `skb_might_realloc()` with an SKB. The helper checks whether the SKB's `dev->name` matches the configured filter when filtering is enabled, asks the generic fault-injection core whether this event should trigger, and, on trigger, expands the head with zero extra headroom and tailroom. The call is allowed for error injection through `ALLOW_ERROR_INJECTION()`.

## Dependencies

The file depends on debugfs, the generic fault-injection framework, SKB and netdevice structures, `pskb_expand_head()`, boot parameter setup, simple debugfs buffer helpers, and late initcall ordering.

## Integration Points

Networking code can call `skb_might_realloc()` at points where SKB pointer stability assumptions should be tested. Test infrastructure and developers configure behavior through the `fail_skb_realloc=` kernel parameter and `/sys/kernel/debug/fail_skb_realloc/` fault-injection controls, plus the local `devname` filter. Generic fault-injection tooling controls probability, interval, task filtering, and related attributes through `struct fault_attr`.

## Risks

`should_fail_net_realloc_skb()` assumes `skb->dev` is valid; callers must not pass SKBs without a device. Reallocation with `GFP_ATOMIC` can fail silently from this wrapper's perspective, so tests should observe downstream behavior rather than expect a reported error. Device-name filtering is string-based and trims only the configured value; renamed devices or namespace-visible name reuse can affect targeting. Because the hook deliberately changes SKB storage, it can expose latent use-after-realloc bugs in callers that cached SKB data pointers.

## Test and Build Signals

Build signals include debugfs and fault-injection support with networking SKB APIs available. Runtime signals include creation of the `fail_skb_realloc` debugfs directory, successful boot-parameter parsing, readable/writable `devname` filter behavior, fault counters advancing under configured probability, and networking tests that continue to pass when selected SKBs are reallocated.
