# Research: sources/linux/tools/net/ynl/pyynl/lib/__init__.py

## Purpose

`pyynl/lib/__init__.py` defines the public Python library surface for YNL by importing and re-exporting spec model classes, runtime netlink classes, exceptions, and the documentation generator.

## Important APIs and Data Structures

- Re-exported spec classes include `SpecAttr`, `SpecAttrSet`, `SpecEnumEntry`, `SpecEnumSet`, `SpecFamily`, `SpecOperation`, `SpecSubMessage`, `SpecSubMessageFormat`, and `SpecException`.
- Re-exported runtime classes include `YnlFamily`, `Netlink`, `NlError`, `NlPolicy`, and `YnlException`.
- Re-exported documentation support includes `YnlDocGenerator`.
- `__all__` explicitly documents the intended import-star/public API set.

## Control Flow

Importing `pyynl.lib` immediately imports `.nlspec`, `.ynl`, and `.doc_generator`, then binds their selected classes into the package namespace. Consumers can then write `from pyynl.lib import YnlFamily` rather than importing deeper modules.

## Dependencies

This initializer depends on the sibling `nlspec.py`, `ynl.py`, and `doc_generator.py` modules. Since `.ynl` itself imports `.nlspec`, import order and circular references must remain compatible.

## Integration Points

`cli.py` imports most of its runtime and parser classes through this package initializer. External library users are expected to use the same stable surface instead of internal module paths.

## Risks

Because imports are eager, `import pyynl.lib` loads YAML/spec, netlink runtime, and documentation generator dependencies even if only one class is needed. Public API changes require synchronized updates to both import statements and `__all__`.

## Test and Build Signals

Runtime signals include `from pyynl.lib import YnlFamily, SpecFamily, YnlDocGenerator` succeeding and import-star exposing only the declared `__all__` names. Packaging signals depend on `pyproject.toml` including `pyynl.lib`.
