# Research: sources/linux/tools/testing/kunit/kunit-completion.sh

## Purpose
Provides bash completion for the KUnit command-line tool names `kunit.py`, `kunit`, and `./tools/testing/kunit/kunit.py`.

## Important APIs/data structures
Defines `_kunit_dir` from the script location and a `_kunit()` completion function. It relies on `COMPREPLY`, `COMP_WORDS` state from `_init_completion`, and hidden `kunit.py` introspection flags `--list-cmds` and `--list-opts`.

## Control flow
When completing the first non-option word, it invokes `kunit.py --list-cmds` and completes subcommands. When completing an option, it invokes either root `--list-opts` or `<subcommand> --list-opts` and filters with `compgen`.

## Dependencies
Depends on bash-completion's `_init_completion`, bash completion builtins, and an executable `kunit.py` adjacent to the completion script.

## Integration points
Integrates tightly with `kunit.py` hidden CLI options. Any new subcommand or option is surfaced automatically if the argparse setup includes `add_completion_opts()`.

## Risks
Completion silently degrades if `_init_completion` is unavailable or `kunit.py` cannot execute. It only completes command names and option names; positional filter globs, paths, and option values fall back to default completion.

## Test/build signals
Manual signal is sourcing this script and confirming `kunit.py <TAB>` lists `run config build exec parse`, while `kunit.py run --<TAB>` lists run-specific flags.
