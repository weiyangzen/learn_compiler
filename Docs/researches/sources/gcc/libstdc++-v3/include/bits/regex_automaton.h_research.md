# Research: sources/gcc/libstdc++-v3/include/bits/regex_automaton.h

## Purpose
This header defines the internal non-deterministic finite automaton representation used by libstdc++ regex compilation and execution. It is the shared in-memory model between the parser/compiler and the runtime executor.

## Important APIs and Data Structures
- `_Opcode` enumerates state kinds such as alternative, repeat, backreference, assertions, lookahead, match, and accept.
- `_State_base` stores the opcode, the main `next` edge, and a union for opcode-specific payloads such as alternate edges, negation flags, subexpression indices, backreference indices, or matcher storage.
- `_State<_Char_type>` wraps `_State_base` with typed matcher construction/destruction and character matching.
- `_NFA_base` stores syntax flags, start state id, subexpression count, a parenthesis stack, and a “has backref” flag.
- `_NFA<_TraitsT>` combines `_NFA_base` with `vector<_State<...>>` and provides insertion helpers for every state kind.
- `_StateSeq<_TraitsT>` represents an in-progress fragment of an NFA during compilation.
- `_GLIBCXX_REGEX_STATE_LIMIT` caps automaton size.

## Control Flow
- The compiler builds an NFA by calling `_NFA` insertion helpers such as `_M_insert_matcher`, `_M_insert_repeat`, `_M_insert_subexpr_begin`, and `_M_insert_accept`.
- Subexpression begin/end insertion updates `_M_subexpr_count` and `_M_paren_stack`.
- `_M_insert_state` appends a new state to the underlying vector and throws `regex_constants::error_space` if the global state limit is exceeded.
- `_StateSeq` appends single states or whole fragments by rewiring `_M_next`, and cloning support exists for constructs that need structural duplication.
- After construction, `_M_eliminate_dummy()` compacts away dummy nodes before execution.

## Dependencies
- Uses `std::function<bool(_CharT)>` for per-state matchers.
- Depends on aligned storage helpers, `vector`, regex constants, and regex error throwing support.
- Includes `bits/regex_automaton.tcc` for definitions such as backreference insertion, cloning, dummy elimination, and debug graph output.

## Integration Points
- `__detail::_Compiler` emits this NFA structure while parsing a pattern.
- `__detail::_Executor` reads state ids, opcodes, matcher functors, subexpression indices, and option flags at match time.
- `basic_regex` in `regex.h` stores a shared pointer to the compiled `_NFA`.
- Debug-only print and DOT hooks give integration with diagnostics and visualization tooling during library development.

## Risks
- `_State_base` uses a manual union plus placement-new destruction for matcher storage; mistakes here are classic lifetime/ABI hazards.
- `_NFA` is intentionally movable but not copyable for performance and ownership reasons; code that accidentally assumes copyability will fail hard.
- The hard state cap prevents runaway automata but can surface as user-visible `error_space` for complex patterns or large counted repetitions.
- Backreferences are tracked as a special capability flag, which matters because executor strategy and complexity behavior can depend on them.

## Test and Build Signals
- The state-limit macro is externally overrideable, which suggests targeted stress tests around automaton growth.
- Debug-only `_M_print` and `_M_dot` methods are useful for structural validation in internal tests.
- Inclusion of `bits/regex_automaton.tcc` means correctness depends on paired template definitions, not just the declarations in this file.
