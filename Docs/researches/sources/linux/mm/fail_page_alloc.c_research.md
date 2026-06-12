# Research: sources/linux/mm/fail_page_alloc.c

## Purpose

`fail_page_alloc.c` implements fault injection for page allocator failures. It lets boot parameters, debugfs controls, or error-injection tooling cause selected page allocations to fail according to a shared `fault_attr` policy and page-allocation-specific filters.

## Important APIs/Data Structures

- The static `fail_page_alloc` object contains a `fault_attr`, booleans for ignoring highmem and reclaim allocations, and a `min_order` threshold.
- `setup_fail_page_alloc()` parses the `fail_page_alloc=` boot parameter into the fault attribute.
- `should_fail_alloc_page()` is the decision point used by page allocation paths.
- `ALLOW_ERROR_INJECTION(should_fail_alloc_page, TRUE)` permits external error-injection frameworks to override the function.
- `fail_page_alloc_debugfs()` creates debugfs controls when fault injection debugfs is enabled.

## Control Flow

`should_fail_alloc_page()` first applies hard filters: orders below `min_order`, `__GFP_NOFAIL`, optionally `__GFP_HIGHMEM`, and optionally `__GFP_DIRECT_RECLAIM` are not failed. If `__GFP_NOWARN` is present it passes `FAULT_NOWARN` to the shared fault-injection decision helper. Remaining calls delegate to `should_fail_ex()` with a size scale of `1 << order`.

Boot-time setup configures the shared fault attributes. Late debugfs initialization creates the `fail_page_alloc` directory and files for `ignore-gfp-wait`, `ignore-gfp-highmem`, and `min-order`.

## Dependencies

This file depends on the kernel fault-injection framework, debugfs, error injection metadata, GFP flag definitions, late initcall support, and page allocator call sites that consult `should_fail_alloc_page()`.

## Integration Points

The page allocator uses `should_fail_alloc_page()` to simulate allocation failure. Test infrastructure can configure the behavior using the `fail_page_alloc=` boot argument or debugfs knobs. Error-injection tooling can hook the function because of `ALLOW_ERROR_INJECTION`.

## Risks

Fault injection must never break `__GFP_NOFAIL` semantics, so that path is explicitly excluded. The default `min_order = 1` means order-0 allocations are not failed unless configured otherwise, reducing blast radius. Ignoring direct-reclaim and highmem allocations by default avoids disrupting broad allocator paths unless a test opts in. Misconfigured injection can still expose rare error paths and cause system instability by design.

## Test/Build Signals

With `CONFIG_FAULT_INJECTION_DEBUG_FS`, debugfs exposes the runtime knobs and late init should create them without errors. Functional signal is allocator call sites receiving simulated failure only when filters and `fault_attr` policy permit it. Boot parameter parsing via `fail_page_alloc=` is another configuration signal.
