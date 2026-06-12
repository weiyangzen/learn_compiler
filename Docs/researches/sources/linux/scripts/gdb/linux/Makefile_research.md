# Research: sources/linux/scripts/gdb/linux/Makefile

## Purpose
This Makefile prepares the `linux` Python package for kernel GDB helpers. In out-of-tree builds it symlinks Python files from source to object tree, and it generates `constants.py` from `constants.py.in` through the C preprocessor.

## Important APIs/data structures
- `symlinks` lists `*.py` files to symlink when `building_out_of_srctree` is set.
- `cmd_gen_constants_py` preprocesses `constants.py.in` and strips the C-header prologue.
- `always-y += constants.py` ensures generated constants are available.

## Control flow
Out-of-tree builds create symlink targets for source Python scripts. The constants rule runs `$(CPP) -E -x c -P` with `c_flags`, then uses `sed` to delete everything through the marker `<!-- end-c-headers -->`.

## Dependencies
It depends on Kbuild, `CPP`, `sed`, and `constants.py.in`.

## Integration points
Generated `constants.py` is imported by multiple Python helpers in this subset, including BPF, clock, interrupts, and KASAN helpers.

## Risks
If preprocessing flags do not match the kernel configuration, Python constants can disagree with the debugged kernel. Out-of-tree symlinks must be refreshed when source files are added or removed.

## Test/build signals
Signals include generated `constants.py`, valid symlinks in out-of-tree builds, and no stale `.pyc`/`.pyo` artifacts after cleaning.
