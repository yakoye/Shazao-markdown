# Shazao（沙枣）

[简体中文](README.md) | [**English**](README.en.md)

A Markdown reader and editor.

**From a line of text to something worth sharing.**

Shazao（沙枣） is a lightweight, native Markdown reader and editor for 64-bit Windows 10 and 11. It is built with C++20, Win32, DirectWrite, Direct2D, and WIC, without Electron, and its interface is not a web page.

**Highlights**

**Fast opening · WYSIWYG editing · Rich diagram editing**

**Single EXE · No installation or account required · Works offline · Free**

Windows only for now: one EXE of about 12.5 MB, no installer, no browser wrapper.


Notes:

- Shazao is not open source for now.
- It goes online only to fetch web images and to check for updates.
- A Mac version is planned.


## Download and run

<a href="https://apps.microsoft.com/detail/9ntw7mf81l2x"><img src="https://get.microsoft.com/images/en-us%20dark.svg" width="200" alt="Get Shazao from the Microsoft Store"></a>

To install the Store version with WinGet, run this command in Windows Terminal.

```powershell
winget install 9NTW7MF81L2X
```

- [Download the latest stable release](https://github.com/yakoye/Shazao-markdown/releases/latest): run the EXE directly, or download and extract the win64 ZIP, which includes release notes and third-party notices. Requires 64-bit Windows 10 or 11.
- History, drafts, recovery copies, image cache, persistent undo, and reading state are stored in `%LOCALAPPDATA%\Shazao` by default and can be managed under Settings ▸ Files and saving. INI files, shortcuts, and the user dictionary remain editable. Legacy folders such as `Shazao-history` remain readable and are not automatically deleted during upgrades.
- To carry the app and its data together, for example on a USB drive, create a `Shazao-data` folder next to the EXE; all data is then kept there (portable mode).
- New versions can be downloaded from Help ▸ Check for updates…, and are verified against the published SHA256SUMS. You can also choose a weekly check in Settings (off by default).
- See the [changelog](doc/CHANGELOG.md) for changes and [GitHub Releases](https://github.com/yakoye/Shazao-markdown/releases) for previous downloads.

## Main features

Shazao combines a lightweight Windows app with tools for reading, writing, and organizing Markdown.

- **Quick notes and command palette** · Enable quick notes in Settings to capture and organize ideas as cards. Press Ctrl+Shift+P to find and run menu commands.
- **Portable and offline** · Run a single EXE without an installer or account. Turn on offline mode or create `Shazao-data` next to the EXE to keep the app and its data together.
- **Editing and reading** · Switch between WYSIWYG, source, and locked reading. Use focus or typewriter mode, or split the window side by side or stacked with both panes scrolling together. Drag or copy paragraphs, edit several places at once, and find and replace in the document, a selection, or a whole folder.
- **Large files** · In testing, a 1 GB file showed its text in about 1 second. Edits, undo, and saves work incrementally. Files over 64 MB save in the background.
- **Rich Markdown** · Render Mermaid diagrams, LaTeX math, GFM and static HTML tables, task lists, footnotes, and alerts. Use text colors, superscripts, subscripts, and syntax highlighting, copy Mermaid diagrams as SVG, and play videos inside the document.
- **Tables** · Add, remove, and move rows and columns, resize, align, sort, merge, and split directly in the page. HTML tables can be edited in place, and CSV files open in aligned columns with sorting, filtering, and duplicate removal.
- **Code and plain text** · Open common source and text files with syntax highlighting, folding, a function outline, bookmarks, line and column navigation, and comment shortcuts. Format JSON and XML, and follow logs as they grow.
- **Compare and merge** · Compare two files or folders side by side, edit them there, and copy changes across. Binary files compare in hex, and Git conflicts can be resolved in a three-way merge.
- **Document organization** · Use the file tree, outline, heading folding, favorites, recent files, tags, and folder search. Select multiple sidebar items, search tabs and drag them between windows, see which documents link to the current one, and preview Wiki links and other links on hover.
- **Images and rich text** · Paste from browsers, Word, or Excel to convert supported structure to Markdown. View, resize, replace, or compress images, and convert between local files and embedded Base64 images.
- **Import and export** · Import Word documents and export HTML, PDF, Word, EPUB, a long picture, or a single Markdown file with embedded images. You can also copy text formatted for WeChat articles. Customize export layout and use CSS templates for batch HTML or PDF export. PDF export uses an installed browser such as Edge or Chrome.
- **Saving and recovery** · Save automatically, or manually with Ctrl+S. Compare and restore local versions, recover drafts after a crash, undo across sessions, and resume reading where you left off.
- **Appearance and languages** · Customize themes, fonts, line spacing, characters per line, interface text size, and shortcuts. Set a separate appearance per folder, search Settings, and choose between Simplified Chinese, Traditional Chinese, and English.

## Background

I have been working on a Markdown editor for Windows called **Shazao（沙枣）**.

![Shazao branches and fruit](doc/images/readme/shazao-fruit.jpeg)

The name comes from my hometown.

I come from a small city in northwestern China. I wanted a plant to represent that place and a spirit familiar to me, so I chose **shazao**, the Russian olive tree.

Shazao is common in northwestern China. It tolerates drought, windblown sand, and saline soil, and can thrive even on poor land.

![Shazao blossoms](doc/images/readme/shazao-blossoms.jpeg)

Around May each year, its blossoms fill the air with fragrance. When I was a child, people would bring a few flowering branches home and put them in a vase, filling the room with their scent.

That is why I named this app **Shazao**. To me, it carries memories of northwestern China, my hometown, and everyday life there.

It started as a small tool for comfortably opening and reading Markdown files. Over time, I added editing, tables, images, export, Mermaid, an outline, and search. It has grown into a tool for everyday Markdown reading and writing.

Shazao is a **native Windows Markdown reader and editor**, built with C++20, Win32, DirectWrite, Direct2D, and WIC. It does not use Electron, and draws its whole interface itself, in a single EXE. (Only playing a video inside a document uses the WebView2 that comes with Windows.)

I want it to be straightforward to use:

- Open Markdown files and read them directly.
- Make changes directly in the formatted document.
- Switch to source view whenever precise Markdown adjustments are needed.
- Work with familiar Markdown content, including outlines, tables, images, code blocks, and task lists.
- Export to HTML, PDF, Word, EPUB, and other supported formats.
- View Mermaid diagrams directly in the editor, including flowcharts, sequence diagrams, state diagrams, class diagrams, ER diagrams, Gantt charts, mind maps, Git graphs, C4 diagrams, timelines, quadrant charts, and XY charts.

When pasting rich text from Word, a browser, Excel, or other apps, Shazao tries to convert it into corresponding Markdown, including headings, formatting, links, lists, tables, and images.

I care about **opening speed, scrolling, input responsiveness, and large-document performance**, so development includes automated, regression, and performance testing.

### Screenshots

These are actual screenshots of `v0.8.8`, taken with the [demo documents](demo/README.md) and other sample files. The interface is shown in Chinese; English and Traditional Chinese are built in.

**Write right in the rendered page**

Images, callouts, flowcharts, and tables sit in the text; click anywhere and edit. The outline and files are on the left, with tabs on top.

![Shazao Light: field notes with an illustration, a callout, and a flowchart](doc/images/readme/v088/light.png)

**Diagrams and math appear as you write**

| Mermaid flowchart and table · Shazao Dark | Formulas and matrices |
| :---: | :---: |
| ![Shazao Dark: a Mermaid flowchart, a table, and a callout](doc/images/readme/v088/dark.png) | ![Shazao Dark: sums, a matrix, and an integral](doc/images/readme/v088/math.png) |

**Split view: the page on the left, its source on the right**

Both panes scroll together and either can be edited. You can also put two different documents side by side.

![Side-by-side split: the rendered page and its Markdown source](doc/images/readme/v088/split.png)

**Edit tables in place, read CSV in columns**

Click into a table and small grips appear beside its rows and columns for selecting, dragging, and menus. CSV files open in aligned columns that you can sort, filter, and clear of duplicates.

| Table | CSV |
| :---: | :---: |
| ![Grips beside the rows and columns of a table](doc/images/readme/v088/table.png) | ![A CSV file shown in aligned columns](doc/images/readme/v088/csv.png) |

**Compare two files**

Changed words are marked. Type to edit either side, or use the arrows to copy a change across.

![Two files compared side by side with changed words marked](doc/images/readme/v088/compare.png)

| Compare folders | Three-way merge for Git conflicts |
| :---: | :---: |
| ![Two folders compared: same, different, and one-sided files](doc/images/readme/v088/compare-folders.png) | ![Three-way merge: left, result, and right](doc/images/readme/v088/merge.png) |

**Read code or long texts in the colors you like**

| Code highlighting · Tokyo Night | A long read · Solarized Light |
| :---: | :---: |
| ![Tokyo Night: Python code and its output](doc/images/readme/v088/tokyo-night.png) | ![Solarized Light: Chinese prose, a quotation, and generous reading space](doc/images/readme/v088/solarized-light.png) |

**Jot it down, find it fast**

Press Ctrl+Alt+Space in any program to save a quick note, or Ctrl+Shift+P to find any command. The start page lists your recent files and folders.

| Quick notes | Command palette |
| :---: | :---: |
| ![The list of quick notes with tags, to-dos, and daily records](doc/images/readme/v088/flash.png) | ![The command palette searching for “compare”](doc/images/readme/v088/palette.png) |

![The start page: new, open, and recent files and folders](doc/images/readme/v088/home.png)

**17 color schemes, previewed with one click**

| Light | Dark |
| :---: | :---: |
| ![Light palette gallery: Shazao, One Light, Tokyo Night Day, Solarized Light, GitHub Light, Catppuccin Latte](doc/images/readme/v088/theme-gallery-light.png) | ![Dark palette gallery: Shazao, Dracula, One Dark, Tokyo Night, Tokyo Night Storm, Nord](doc/images/readme/v088/theme-gallery-dark.png) |

## Hello, Shazao

Open [`demo/`](demo/README.md) and start with the [first document](demo/01-你好，沙枣.md). The collection covers reading and writing, diagrams and math, code and planning, prose, and a Markdown cheat sheet. These Chinese-language documents can also be reused for recordings and demos.

For a closer look at its compact design and everyday workflow, see [Small, fast, and capable](demo/07-小而快，也完整.md), or try [Tables you can work with](demo/08-表格不止能看.md).

## Development plans

Stability and data safety come first. Feedback is addressed and verified one item at a time. The following items are planned; see the [roadmap](doc/PUBLIC_ROADMAP.md) for progress and priorities:

- Refine what is already there first: working with tables, lists, split panes, and the compare window.
- Keep improving Chinese typography and the fidelity of Word, PDF, and HTML export.
- Improve diagram text layout and support more Mermaid and SVG syntax.
- Keep startup, scrolling, typing, and large files fast, with measurements for every version.
- Improve the help, and keep reviewing the English and Traditional Chinese interfaces.
- Keep validating IMEs, displays with different scaling, and export pagination.

## Version history

Recent release notes and the full version history are kept in the [changelog](doc/CHANGELOG.md). The README focuses on the app introduction and getting started. See the corresponding [release notes](https://github.com/yakoye/Shazao-markdown/releases) for validation details and known issues.

## Feedback

The project is currently closed source and distributes Windows executables only. GitHub is used for release notes, downloads, and issue reports.

If you encounter Markdown rendering errors, editing problems, compatibility issues, or have feature suggestions, please share them through [GitHub Issues](https://github.com/yakoye/Shazao-markdown/issues) or the [Appinn forum](https://meta.appinn.net/t/topic/93080).

**Please point out problems, report bugs, and tell me what you need.**

## What people say

The following are English translations of comments originally posted in Chinese.

> “This tiny footprint is unbeatable.”  — [flintt](https://meta.appinn.net/t/topic/93080/92)

> “Shazao keeps getting more comfortable to use.”  — [kat](https://meta.appinn.net/t/topic/93080/64)

> “My needs are simple, and it can replace Typora for me now.”  — [914066828](https://meta.appinn.net/t/topic/93080/2)

> “It really is very clean and simple.”  — [patpat](https://meta.appinn.net/t/topic/93080/13)

> “Wow, it is so small. If I had known earlier, I would not have spent time building my own Markdown editor.”  — [flintt](https://meta.appinn.net/t/topic/93080/21)

> “Works well. I love using it.”  — [Time](https://meta.appinn.net/t/topic/93080/23)

> “Damn, it has been a long time since I came across something this polished. It opens extremely fast and is very lightweight.”  — [xmmdg](https://meta.appinn.net/t/topic/93080/31)

> “It is fast: updates are quick, startup is quick. I have replaced Tinta, Typora, and my other Markdown readers and editors with it.”  — [foolsic](https://meta.appinn.net/t/topic/93080/32)

> “Shazao is powerful, clear, compact, and easy to use. I am moving over from other tools.”  — [david9310](https://meta.appinn.net/t/topic/93080/33)

> “It really is fast!!! After a quick try, it directly replaced Typora for me.”  — [leeyaunlong](https://meta.appinn.net/t/topic/93080/34)

> “Great!! It feels light and has a full set of features. For my own needs, it has already replaced Typora.”  — [YUIoTer](https://meta.appinn.net/t/topic/93080/37)

> “It really is excellent. Until now I always edited Markdown in Sublime Text. Even the greater capabilities of tools such as VS Code did not persuade me to switch, because I care about resource use and responsiveness. When Shazao first appeared, it seemed not to support multiple files and tabs, so I gave up after trying it. This time, it already meets my needs.”  — [jxcangel](https://meta.appinn.net/t/topic/93080/53)

> “Microsoft should take this project on and retire Notepad for good.”  — [patpat](https://meta.appinn.net/t/topic/93080/57)

Thank you to everyone making Shazao part of their day and pointing out where it can improve. Specific feedback helps make it more comfortable to use, one detail at a time.

## Star history

If Shazao helps you, consider giving it a star on [GitHub](https://github.com/yakoye/Shazao-markdown).

[![Star History Chart](https://api.star-history.com/svg?repos=yakoye/Shazao-markdown&type=Date)](https://www.star-history.com/#yakoye/Shazao-markdown&Date)

## Documentation

[Changelog](doc/CHANGELOG.md) · [Roadmap](doc/PUBLIC_ROADMAP.md) · [Demo documents](demo/README.md) · [Documentation index](doc/PUBLIC_DOCS.md)

Detailed release notes are kept in the changelog, with candidate and stable releases identified separately. See each release for its validated scope and known issues. Detailed supporting documents are currently in Chinese.

## Thank you for your support

Every contribution, suggestion, and kind word helps keep Shazao moving forward.

| Supporter | Message |
| :--- | :--- |
| \*驿 | 加油 |
| c\*x | 感谢作者 |
| \*武 | 加油 |
| \*春 | 西北人，md 用户 |
| \*喂 | 好久没见纯cpp的md阅读器了，完成度很高 |
| \*员 | 沙枣用户，加油 |

Names retain the masking shown in the payment records. Messages are preserved in their original Chinese; amounts are omitted.

Thanks to kat*明 for designing the logo, and to everyone on the Appinn forum for their comments and suggestions.

## Special thanks

- Claude, for a great deal of the work
- ChatGPT, for the first prototype, where all the ideas began
- Gemini, for the interface redesign
- github-actions[bot]
