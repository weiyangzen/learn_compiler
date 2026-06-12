# Research: sources/linux/net/netfilter/nft_dynset.c

## Purpose
`nft_dynset.c` implements the `dynset` expression, allowing packet evaluation to add, update, or delete set elements dynamically. It can also attach cloned per-element expressions to new set elements.

## Important APIs/data structures
The main state is `struct nft_dynset`, which stores the target set, extension template, operation, key/data source registers, flags, timeout, optional expression array, and set binding. Important helpers include `nft_dynset_new()`, `nft_dynset_eval()`, `nft_dynset_expr_setup()`, `nft_dynset_expr_alloc()`, and `nft_dynset_ext_add_expr()`.

## Control flow
Init validates set name/op/key register, parses flags and timeout, looks up the set, rejects object/constant/non-updatable sets, validates map data registers, and checks expression compatibility with set expression definitions. It prepares a set extension template for key, optional data, expressions, and timeout, binds the set, and gives unbounded dynamic sets a default `0xffff` size. Evaluation deletes directly for delete ops. For add/update, it calls the set update method with the expression and registers. Existing elements refresh timeout on update and execute element expressions. Misses break unless inverted behavior is requested.

## Dependencies
The file depends on nf_tables sets, set extension templates, set element allocation/destruction, expression cloning, timeout conversion, and the nf_tables commit mutex during init.

## Integration points
`nft_dynset_new()` is called by set backends through the expression pointer passed to `set->ops->update()`. The expression binds and activates/deactivates the target set via nf_tables set lifecycle helpers.

## Risks
Atomic element allocation runs with `GFP_ATOMIC`; failures simply prevent insertion and affect verdict behavior through set update results. Expression arrays must match set expression slots exactly or cloned elements become inconsistent. Timeout refresh uses `READ_ONCE/WRITE_ONCE` and jiffies arithmetic. A dynamic set with size zero is silently capped to `0xffff`, which matters for resource expectations.

## Test/build signals
Runtime tests should cover add, update, delete, inverted mode, timeout refresh, maps with data registers, sets with one and multiple element expressions, anonymous/named sets, and capacity behavior. Build signals include `dynset` expression registration and clean destruction of cloned expressions on init error.
