# Research: sources/gcc/libstdc++-v3/include/bits/regex_executor.h

## Purpose
This header declares the internal regex executor that runs a compiled NFA against an input range. It is the runtime engine behind `regex_match`, `regex_search`, iterators, and replacement.

## Important APIs and Data Structures
- `__detail::_Executor<_BiIter, _Alloc, _TraitsT>` is the central engine.
- `_Search_mode` selects between `_BFS` and `_DFS` execution strategies.
- `_Match_mode` selects exact-match versus prefix/search semantics.
- Core state includes the compiled `_NFA`, current and original iterators, output `match_results` storage, repetition counters, BFS queues, and visited-state tracking.
- Handler methods map directly to automaton opcodes: repeat, subexpression begin/end, line assertions, word boundaries, lookahead, match, backreference, accept, and alternatives.
- `_ExecutorFrame` is forward-declared for DFS stack-frame management.

## Control Flow
- Construction captures the input range, compiled regex, flags, and execution policy, and allocates a visited-state array for BFS mode.
- `_M_match()` starts from the input beginning and requires full consumption; `_M_search_from_first()` allows prefix acceptance; `_M_search()` handles moving the starting position through the haystack.
- `_M_main()` dispatches to either DFS or BFS implementations.
- Each state visit is routed through `_M_node()` to the relevant `_M_handle_*` method based on opcode semantics.
- Boundary-sensitive helpers `_M_at_begin()`, `_M_at_end()`, `_M_word_boundary()`, `_M_lookahead()`, and `_M_is_line_terminator()` interpret flags and traits while matching.

## Dependencies
- Depends on `basic_regex`, `match_results`, regex constants, the internal NFA representation, locale/ctype classification, and the implementation file `bits/regex_executor.tcc`.
- Uses vectors extensively for frames, captures, repetition bookkeeping, and BFS queues.

## Integration Points
- `__regex_algo_impl` in `regex.h` chooses when and how to instantiate this executor.
- The executor consumes the NFA built by `_Compiler` and the trait data embedded in that automaton.
- `match_results`, `regex_iterator`, and `regex_token_iterator` all rely on the captures produced here.
- Matching flags from `regex_constants.h` directly alter boundary and search behavior inside this class.

## Risks
- BFS mode manually allocates a `bool[]` visited-state buffer, so lifetime and initialization behavior are correctness-critical.
- Backreferences and complex repetition can create expensive search spaces; the dual DFS/BFS design exists partly to manage those tradeoffs.
- The multiline handling contains a `FIXME` for Unicode line/paragraph separators in ECMAScript mode, signaling incomplete line-terminator coverage.
- Repetition bookkeeping in `_M_rep_count` and solution tracking in `_M_has_sol` are subtle stateful areas where off-by-one errors would corrupt captures or greediness behavior.

## Test and Build Signals
- The file ends by including `bits/regex_executor.tcc`, so algorithmic behavior is split across declaration and implementation.
- Match-flag interactions such as `match_prev_avail`, `match_not_bol`, and multiline mode are explicit regression targets.
- Strategy differences between DFS and BFS imply the library needs tests that compare semantic equivalence under both executor policies.
