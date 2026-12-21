# Changelog

All notable changes to this project are documented in this file.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and the project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.1.2] - 2026-12-21

### Changed

- Dev dependencies updated to their current releases (hypothesis 6.177, mypy 2.5, pytest 9.2, ruff 0.17.8,
  wemake-python-styleguide 1.9.1) and maturin build requirement to `>=1.16,<2`.
- GitHub Actions workflows updated to `astral-sh/setup-uv@v10.4.2`.
- Updated repository URLs, CI badge, and documentation references to `troyan-dy/fast-math-rs`.

## [0.1.1] - 2026-10-24

### Changed

- The dev dependencies are raised to their current releases (hypothesis 6.170, mypy 2.4, pytest 9.1,
  pytest-cov 7.1, ruff 0.17), and CI to the current majors of its actions (checkout v7, setup-python v7,
  setup-uv v10, upload-artifact v7, download-artifact v8). The package itself is unchanged.
- The Python code of the repository is checked by wemake-python-styleguide too (`flake8 --select=WPS`, configured
  in `setup.cfg`); the tests, the benchmarks and the release script are adjusted to it, the package is unchanged.
- A SessionStart hook in `.claude/` installs the dev dependencies in a Claude Code cloud session.

## [0.1.0] - 2026-10-17

### Added

- The Rust core and its Python package `fast_math`:
  - arithmetic with the semantics of the Python operators: `add`, `sub`, `mul`, `div`, `floordiv`, `mod`,
    `pow`, `abs`, `sqrt`; an `int` with an `int` gives an `int`, anything with a `float` a `float`;
  - number theory on 64-bit integers: `gcd`, `lcm`, `factorial`, `fibonacci`, `is_prime` (a deterministic
    Miller-Rabin test, exact for every 64-bit integer) and `primes_up_to` (a sieve that releases the GIL).
- 64-bit integers with checked arithmetic: a result or an argument beyond 64 bits raises `OverflowError`.
- Type stubs, checked against the extension by `stubtest`, and `py.typed`.
- abi3 wheels for CPython 3.11+ and wheels for free-threaded CPython 3.14t, on which the module keeps the GIL
  off; Linux (glibc, musl; x86_64, aarch64), macOS (x86_64, arm64) and Windows (x64).
- Property tests of every function against Python itself with hypothesis, Rust unit tests of the core, and
  benchmarks against the builtins and plain Python (`docs/benchmarks.md`).

[Unreleased]: https://github.com/troyan-dy/fast-math-rs/compare/v0.1.2...HEAD
[0.1.2]: https://github.com/troyan-dy/fast-math-rs/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/troyan-dy/fast-math-rs/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/troyan-dy/fast-math-rs/releases/tag/v0.1.0
