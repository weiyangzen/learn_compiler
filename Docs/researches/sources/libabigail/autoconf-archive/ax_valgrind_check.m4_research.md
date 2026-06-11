# Research: sources/libabigail/autoconf-archive/ax_valgrind_check.m4

Source group: `group-004731-2693d6102306`
Grouped report: `Docs/researches/groups/group-004731-2693d6102306_research.md`

## `sources/libabigail/autoconf-archive/ax_valgrind_check.m4`
- Purpose: Autoconf macro that detects Valgrind/tools and emits reusable Automake rules for `check-valgrind` targets.
- Important symbols: `AX_VALGRIND_DFLT`, `AX_VALGRIND_CHECK`, generated `VALGRIND_CHECK_RULES`, per-tool enable vars, and emitted rules for `memcheck`, `helgrind`, `drd`, `sgcheck`.
- Dependencies: Valgrind binary and tool support, Automake variables like `LOG_COMPILER`, optional libtool execution wrapper.
- Integration role: plugs valgrind test orchestration into generated `Makefile`s without handwritten duplication.
- Risks: embedded makefile text is dense and easy to break; experimental sgcheck is mapped to `exp-sgcheck`; diagnostics depend on configure-time detection matching runtime environment.
- Study notes: the generated rules deliberately keep going with `-k` across tools, but individual test-suite runs still fail on Valgrind errors via `--error-exitcode=1`.
