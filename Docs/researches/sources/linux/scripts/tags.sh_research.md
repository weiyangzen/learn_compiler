# Research: sources/linux/scripts/tags.sh

## Purpose
`tags.sh` generates source-navigation indexes for the kernel: `tags`, `TAGS`, `gtags`, or `cscope`.

## Important APIs/Data Structures
Key functions include `find_arch_sources()`, `find_arch_include_sources()`, `find_include_sources()`, `find_other_sources()`, `all_sources()`, `all_compiled_sources()`, `all_target_sources()`, `all_kconfigs()`, `docscope()`, `dogtags()`, `setup_regex()`, `exuberant()`, `emacs()`, and `xtags()`. Large regex arrays extract kernel macro-defined symbols for ctags/etags.

## Control Flow
The script builds a `find` ignore expression from `RCS_FIND_IGNORE` and `IGNORE_DIRS`, decides source-tree path mode, computes architecture coverage from `SRCARCH`/`ALLSOURCE_ARCHS`, then dispatches on the requested mode. It can generate cscope files, feed GNU Global, or run ctags/etags with kernel-specific regexes and cleanup of structure forward declarations.

## Dependencies
It depends on Bash, `find`, `sed`, `awk`, `grep -P`, `xargs`, `realpath`, ctags/etags, cscope, or gtags depending on mode. It uses Kbuild environment variables such as `SUBARCH`, `SRCARCH`, `srctree`, `KBUILD_ABS_SRCTREE`, and `COMPILED_SOURCE`.

## Integration Points
Developer targets like `make tags`, `make TAGS`, `make cscope`, and `make gtags` use this script for navigation metadata.

## Risks
Shell-assembled `find` predicates and `xargs` command lines are sensitive to spaces in paths. Regex maintenance is ongoing because many kernel symbols are created by macros. Tool flavor detection changes ctags flags.

## Test/Build Signals
Successful runs create or update `tags`, `TAGS`, `cscope.files`/`cscope.out`, or GNU Global databases. Verbose Kbuild can enable `set -x` through `KBUILD_VERBOSE=1`.
