# Research: sources/linux/tools/power/pm-graph/Makefile

## Purpose
This Makefile installs and uninstalls the pm-graph Python tools, configuration files, command symlinks, and man pages. There is no compilation step.

## Important APIs/Data Structures
Key variables are `DESTDIR`, `BINDIR`, `MANDIR`, `LIBDIR`, `INSTALL`, and `INSTALL_DATA`. Targets are `all`, `install`, `uninstall`, and `help`.

## Control Flow
`all` prints that there is nothing to build. `install` first runs `uninstall`, creates the pm-graph lib/config directories, installs `sleepgraph.py`, `bootgraph.py`, config profiles, creates `/usr/bin`-style symlinks for `bootgraph` and `sleepgraph`, and installs man pages. `uninstall` removes symlinks, man pages, config contents, Python cache files, and directories if empty. `help` prints target descriptions.

## Dependencies
It depends on `/usr/bin/install`, `rm`, `rmdir`, `ln`, shell conditionals, and the listed pm-graph source/config/manpage files existing next to the Makefile.

## Integration Points
Distribution packaging or manual `make install` uses this file. The installed `bootgraph` symlink points to `../lib/pm-graph/bootgraph.py`, which imports `sleepgraph.py` from the same library directory.

## Risks
`install` calls `uninstall`, so local modifications under the install destination can be removed. The symlink target assumes a specific relative `/usr/bin` to `/usr/lib` layout. `rm -f $(DESTDIR)$(LIBDIR)/pm-graph/config/*` can remove any extra files in that config directory.

## Test/Build Signals
Run `make all`, `make help`, and staged `make DESTDIR=<tmp> install uninstall`. Verify installed scripts, symlinks, man pages, and config files are present and removed as expected.
