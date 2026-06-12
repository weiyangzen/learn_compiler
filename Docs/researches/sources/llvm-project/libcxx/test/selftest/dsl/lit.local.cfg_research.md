# Research: sources/llvm-project/libcxx/test/selftest/dsl/lit.local.cfg

## Purpose
Serializes the active lit substitution table for the DSL selftest directory so `dsl.sh.py` can consume substitutions without premature recursive expansion.

## Important APIs/Data Structures
- Uses `config.substitutions`, `pickle.dumps`, `base64.b64encode`, and appends a `%{substitutions}` substitution containing the encoded byte stream.

## Control Flow
- When lit enters this directory, the config pickles the current substitution pairs, base64-encodes them as UTF-8 text, and appends the encoded value to the substitution list before test execution.

## Dependencies
- Depends on lit `config` and Python `base64`/`pickle`; the consumer is trusted in-tree test code.

## Integration Points
- Bridges normal lit configuration and the Python unit tests that need an unexpanded view of substitutions such as `%{exec}` containing `%{temp}`.

## Risks
- Pickle compatibility, non-picklable substitution contents, or accidental expansion before serialization would make the DSL selftest fail during setup.

## Test/Build Signals
- Passing or expected-failing lit status is the primary build signal for this selftest.
