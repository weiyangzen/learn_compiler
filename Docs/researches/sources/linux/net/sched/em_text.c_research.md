# Research: sources/linux/net/sched/em_text.c

## Purpose
`em_text.c` implements `TCF_EM_TEXT`, an extended match that searches for a byte pattern in a packet range using the kernel textsearch subsystem.

## Important APIs and Data Structures
- `em_text_ops` registers the ematch kind.
- `struct text_match` stores from/to offsets and layers plus a prepared `struct ts_config`.
- User configuration uses `struct tcf_em_text` followed by the pattern bytes.
- Matching uses `skb_find_text()`.

## Control Flow
`em_text_change()` validates fixed header and pattern length, checks that the from layer/range is not after the to layer/range, and prepares a textsearch configuration. If the requested algorithm is missing, it retries with `TS_AUTOLOAD`, briefly dropping/reacquiring RTNL through the textsearch load path and returning `-EAGAIN` after successful autoload so the request can be replayed. On success it stores the range and prepared config.

`em_text_match()` resolves both base layer pointers, converts them to skb data offsets, applies configured offsets, and calls `skb_find_text()`. Destroy releases the textsearch config and private state. Dump emits the text config header and appends the stored pattern.

## Dependencies
The module depends on the textsearch subsystem, skb range searching, TC ematch core, RTNL/module autoload behavior, and `tc_em_text` UAPI definitions.

## Integration Points
It provides payload text matching as a predicate for ematch-capable classifiers. Textsearch algorithms are selected by user-supplied algorithm name and may be loaded as modules.

## Risks
Range validation only compares layer and offset ordering at configuration time; runtime layer resolution can still fail. The autoload path must return `-EAGAIN` after loading so the classifier request can be retried with stable module state. Textsearch range endpoints are derived from skb data offsets, so invalid or unexpected layer bases result in non-match.

## Test/Build Signals
Build signal is registration of `TCF_EM_TEXT`. Runtime tests should cover valid search hits/misses, invalid range ordering, short config payloads, missing textsearch algorithm autoload and retry, dump round trip, destruction cleanup, and use with inverted/compound ematch expressions.
